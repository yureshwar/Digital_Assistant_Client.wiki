### **Project Blueprint: Decoupling the Digital Assistant Core SDK**

**Overall Goal:** Refactor the codebase to separate the core recording/replaying functionality into a framework-agnostic SDK. The existing React application will be refactored to become a consumer of this SDK, which will allow for custom UI development by integrators.

---

### **Proposed Architecture**

This diagram shows the new, decoupled architecture. The core logic is encapsulated within a self-contained, framework-agnostic SDK, which is unlocked via a token provided by the UI application. The UI application is solely responsible for the user-facing login flow.

```mermaid
graph TD
    subgraph Browser
        WebPageDOM["Web Page (Target)"]
        
        subgraph "Consuming Application (e.g., Chrome Extension)"
            ReactUI["React UI (App)<br/>- UI Components<br/>- Login Button"]
            KeycloakJS["keycloak-js Library<br/>(Handles Redirects & Token Management)"]
        end
    end

    subgraph "Framework-Agnostic Library"
        CoreSDK["**Core SDK (@digital-assistant/core)**<br/>Contains the Public API, Recorder, Replayer,<br/>AuthService, and an Internal Redux Store."]
    end
    
    subgraph "External Services"
        KeycloakServer["Keycloak Server"]
    end

    %% --- Interactions ---
    User --> ReactUI

    %% 1. Authentication Flow (Handled by UI Application)
    ReactUI -- "triggers login()" --> KeycloakJS
    KeycloakJS -- "Redirects User" --> KeycloakServer
    KeycloakServer -- "User logs in, redirects back with code" --> KeycloakJS
    KeycloakJS -- "Exchanges code for token" --> KeycloakServer
    KeycloakServer -- "Returns JWT Token" --> KeycloakJS
    KeycloakJS -- "makes token available to" --> ReactUI
    
    %% 2. SDK Authorization Flow
    ReactUI -- "Calls initialize({ token })<br/><i>This verifies the token & enables the SDK</i>" --> CoreSDK
    
    %% 3. Core SDK Operation
    CoreSDK -- "Adds Listeners & Simulates Clicks" <--> WebPageDOM

    %% --- Styling ---
    style CoreSDK fill:#d4edda,stroke:#155724,stroke-width:2px,color:#155724
    style KeycloakJS fill:#cfe2ff,stroke:#0d6efd
```

---

### **Epic 1: Core Functionality SDK Extraction**

**Goal:** To extract all business logic for recording, replaying, state management, and authentication from the current React/Chrome Extension codebase into a self-contained, framework-agnostic SDK that has no dependency on browser extension APIs.

#### **User Story 1.1: SDK Scaffolding and Build Process**
*   **Task 1.1.1: Initialize a new project/workspace for the core SDK.**
    *   **Objective:** Create a dedicated, isolated directory and `package.json` for the new core SDK.
    *   **Detailed Instructions:** Create a `packages/core` directory. Inside it, run `npm init -y` and configure the `package.json` with the correct `name` (`@digital-assistant/core`), `main`, `module`, and `types` entries pointing to a `dist` folder.
*   **Task 1.1.2: Configure a bundler (Webpack) for the SDK.**
    *   **Objective:** To set up Webpack to compile the SDK's TypeScript code into UMD and ESM module formats for wide compatibility.
    *   **Detailed Instructions:** Install `webpack`, `webpack-cli`, `ts-loader`, and `typescript` as dev dependencies in the new package. Create a `webpack.config.js` that takes `./src/index.ts` as the entry point and outputs a UMD bundle to `dist/digital-assistant-sdk.umd.js`.
*   **Task 1.1.3: Set up TypeScript configuration for the SDK.**
    *   **Objective:** To create a dedicated `tsconfig.json` for the SDK that enforces strict type checking and generates TypeScript declaration files (`.d.ts`) for consumers.
    *   **Detailed Instructions:** Create a `tsconfig.json` in `packages/core`. Set `compilerOptions.declaration` to `true` and configure `outDir` to `./dist`. Ensure `strict` mode is enabled.

#### **User Story 1.2: Abstract and Migrate Core Logic**
*   **Task 1.2.1: Migrate event recording logic from `content.ts`.**
    *   **Objective:** To move the DOM event listening logic from the content script into a reusable `Recorder` class within the SDK.
    *   **Detailed Instructions:** Create a `Recorder.ts` file in the SDK. Copy the event listener logic (`click`, `keydown`, `change`) and `getCssSelectorForElement` helper from `src/content/content.ts`. The `Recorder` class should accept a callback in its constructor (`onActionCaptured`) to send captured data back to the SDK.
*   **Task 1.2.2: Migrate event replaying logic from `content.ts`.**
    *   **Objective:** To move the DOM event simulation logic from the content script into a reusable `Replayer` class within the SDK.
    *   **Detailed Instructions:** Create a `Replayer.ts` file in the SDK. Copy the logic responsible for finding elements by selector and dispatching events (e.g., `.click()`) from the `replay-recording` message handler in `src/content/content.ts`. Wrap this in a `play(actions)` method.
*   **Task 1.2.3: Design and Implement the Public SDK API.**
    *   **Objective:** To create the main `DigitalAssistantSDK` class that orchestrates the `Recorder` and `Replayer` and exposes a clean public interface.
    *   **Detailed Instructions:** Create the main `index.ts` file for the SDK. Implement a `DigitalAssistantSDK` class that instantiates the `Recorder` and `Replayer`. Expose public methods like `startRecording()`, `stopRecording()`, and `playRecording(actions)`.

#### **User Story 1.3: Decouple from Chrome Extension APIs**
*   **Task 1.3.1: Replace `chrome.runtime.sendMessage` with an internal event emitter.**
    *   **Objective:** To remove the direct dependency on the Chrome runtime messaging system by using an internal callback mechanism.
    *   **Detailed Instructions:** Ensure the `Recorder` class from Task 1.2.1 uses its `onActionCaptured` callback to communicate, completely removing any `chrome.runtime.sendMessage` calls.
*   **Task 1.3.2: Consolidate state management from `background.ts`.**
    *   **Objective:** To move the stateful logic (like tracking `isRecording`) from the background script into the SDK itself.
    *   **Detailed Instructions:** Replicate the state management logic from `src/background/background.ts` inside the `DigitalAssistantSDK` class. This logic will later be moved to Redux.

#### **User Story 1.4: Internalize State Management with Redux**
*   **Task 1.4.1: Move Redux dependencies and slices to the SDK.**
    *   **Objective:** To make the SDK self-sufficient by giving it its own Redux store and state definitions.
    *   **Detailed Instructions:** Add `@reduxjs/toolkit` and `redux` as dependencies to the SDK. Copy the slice definitions (`recordingSlice.ts`, `authSlice.ts`) into a new `packages/core/src/store` directory and configure an internal Redux store.
*   **Task 1.4.2: Refactor SDK methods to use the internal Redux store.**
    *   **Objective:** To connect the SDK's public API and internal modules to its Redux store, making Redux the single source of truth for state.
    *   **Detailed Instructions:** Refactor the SDK's public methods (`startRecording`, etc.) to dispatch actions to the internal store instead of managing state via local class properties. The `Recorder`'s callback should also dispatch an `addAction` action.
*   **Task 1.4.3: Create a public subscription method.**
    *   **Objective:** To allow external UIs to listen for state changes within the SDK.
    *   **Detailed Instructions:** Implement a `subscribe(callback)` method on the `DigitalAssistantSDK` class. This method will use the internal Redux store's `subscribe` function and return an `unsubscribe` function for cleanup.

#### **User Story 1.5: Implement JWT Authentication Service**
*   **Task 1.5.1: Migrate authentication logic into the SDK.**
    *   **Objective:** To move the JWT validation logic into a self-contained service within the SDK.
    *   **Detailed Instructions:** Add `jwt-decode` as a dependency to the SDK. Create an `AuthService.ts` module that can decode a JWT and verify its expiration (`exp`) claim.
*   **Task 1.5.2: Implement a guarded `initialize` method.**
    *   **Objective:** To create a mandatory initialization step for the SDK that validates the user's token.
    *   **Detailed Instructions:** Create an `async initialize({ token })` method on the `DigitalAssistantSDK` class. This method will use the `AuthService` to validate the token. If invalid, it should throw an error. If valid, it should dispatch an action to set the SDK's state to authenticated.
*   **Task 1.5.3: Protect all public API methods.**
    *   **Objective:** To prevent any core functionality from running if the SDK has not been authenticated.
    *   **Detailed Instructions:** Add a guard clause to the beginning of all public methods (`startRecording`, etc.) that checks the authentication state from the Redux store. If the SDK is not authenticated, the method should exit early and log an error.

---

### **Epic 2: UI and Application Integration**

**Goal:** To refactor the existing React-based Chrome Extension to become a pure UI consumer of the new core SDK, and to properly handle the user-facing authentication flow.

#### **User Story 2.1: Refactor the React UI to Consume the SDK**
*   **Task 2.1.1: Remove old logic and install the SDK.**
    *   **Objective:** To clean the React project of all now-redundant business logic and link the new core SDK for local development.
    *   **Detailed Instructions:** Delete the `src/content` and `src/background` directories. Remove the migrated services and Redux slices from the React app. Use `npm link` to add `@digital-assistant/core` as a local dependency.
*   **Task 2.1.2: Instantiate and initialize the SDK in the React App.**
    *   **Objective:** To create a single, shared instance of the SDK and initialize it when the application loads.
    *   **Detailed Instructions:** Use a React Context provider (`SdkProvider.tsx`) to instantiate the `DigitalAssistantSDK` once. This provider will be responsible for holding the SDK instance.
*   **Task 2.1.3: Connect React components to the SDK.**
    *   **Objective:** To replace Redux `useDispatch` hooks in components with direct calls to the SDK instance.
    *   **Detailed Instructions:** In UI components, use a context hook (`useSdk`) to get the SDK instance. Change `onClick` handlers and other event listeners to call SDK methods directly (e.g., `sdk.startRecording()`).
*   **Task 2.1.4: Sync UI state using the SDK's subscription.**
    *   **Objective:** To make the UI reactive to state changes from within the SDK.
    *   **Detailed Instructions:** Create a custom hook (`useSdkState`) that uses the `sdk.subscribe()` method. This hook will listen for state changes from the SDK and use `useState` to trigger component re-renders with the new state.

#### **User Story 2.2: Documentation and Vanilla JS Example**
*   **Task 2.2.1: Write comprehensive API documentation.**
    *   **Objective:** To create clear, developer-facing documentation for the SDK's public API.
    *   **Detailed Instructions:** Use JSDoc comments to document the `DigitalAssistantSDK` class and all its public methods, parameters, and return values.
*   **Task 2.2.2: Create a minimal "vanilla" JavaScript example.**
    *   **Objective:** To prove the SDK is framework-agnostic by using it in a plain HTML/JS file.
    *   **Detailed Instructions:** Create an `index.html` file that includes the bundled SDK. Use plain JavaScript to instantiate the SDK, call its methods via button clicks, and log state changes to the console.

#### **User Story 2.3: Implement Keycloak Login Flow in the UI Application**
*   **Task 2.3.1: Install and Configure `keycloak-js`.**
    *   **Objective:** To add and configure the official Keycloak client library for handling the browser-based login flow.
    *   **Detailed Instructions:** Add the `keycloak-js` library to the React application. Create a configuration file (`keycloak.ts`) with the realm, client ID, and server URL.
*   **Task 2.3.2: Implement the Keycloak Initialization and Login Logic.**
    *   **Objective:** To manage the user login process via redirects.
    *   **Detailed Instructions:** In the application's entry point, initialize the Keycloak instance. Provide a "Login" button that calls the `keycloak.login()` method to redirect the user.
*   **Task 2.3.3: Handle Login Callback and Token Management.**
    *   **Objective:** To acquire and manage the JWT after a successful login.
    *   **Detailed Instructions:** The `keycloak-js` library handles the redirect callback. Once complete, the JWT will be available via the `keycloak.token` property. Implement logic to handle token refreshes using `keycloak.updateToken()`.
*   **Task 2.3.4: Pass the Acquired Token to the Core SDK.**
    *   **Objective:** To complete the handshake between the UI application and the Core SDK.
    *   **Detailed Instructions:** After a successful login and once `keycloak.token` is available, call the `sdk.initialize({ token: keycloak.token })` method. This securely "unlocks" the SDK's functionality for the authenticated user.