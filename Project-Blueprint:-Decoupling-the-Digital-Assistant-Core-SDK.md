### **Comprehensive Project Plan: Decoupling the Digital Assistant Core SDK**

**Overall Goal:** Refactor the codebase to separate the core recording/replaying functionality into a framework-agnostic SDK. The existing React application will be refactored to become a consumer of this SDK, which will allow for custom UI development by integrators.

### **Final Architecture Diagram**

This diagram visually represents the final architecture, showing the internal modules of the SDK and how they interact with the UI and backend services.

```mermaid
graph TD
    subgraph Browser
        WebPageDOM["Web Page (Target)<br/>(for Record/Replay)"]
        
        subgraph "Consuming UI Application"
            ReactUI["**React UI Application**"]
            subgraph "UI Components & Views"
                Dashboard["Dashboard (Flow List, Search)"]
                Editor["Flow Editor UI"]
                PermissionsUI["Permissions/Sharing Modal"]
                Navbar["Navbar (Language Selector)"]
            end
            KeycloakJS["keycloak-js Library"]
            i18n["i18next Instance"]
            
            ReactUI --> Dashboard & Editor & PermissionsUI & Navbar
        end
    end

    subgraph "Framework-Agnostic Library"
        CoreSDK["**Digital Assistant Core SDK**<br/><br/>**Public API (Facade)**<br/>(initialize, subscribe, getFlows, saveFlow, etc.)<br/><br/>**Internal Modules:**<br/>- API Service Layer (HTTP)<br/>- DOM Engine (Record/Replay)<br/>- Speech Engine (STT/Profanity)<br/>- **Feature Flag Management**<br/><br/>**Internal Redux Store**<br/>(Single Source of Truth)"]
    end
    
    subgraph "Backend Services"
        APIServer["Digital Assistant API<br/>(Flows, Permissions, Flags, etc.)"]
        KeycloakServer["Keycloak Auth Server"]
    end

    %% --- UI to SDK Interactions ---
    ReactUI -- "Calls methods<br/>e.g., sdk.getFlows()" --> CoreSDK
    CoreSDK -- "Publishes state updates via<br/>subscribe(callback)" --> ReactUI
    KeycloakJS -- "Provides JWT to" --> ReactUI

    %% --- SDK to Backend Interactions ---
    CoreSDK -- "Makes authenticated API calls" --> APIServer
    CoreSDK -- "Validates JWT provided during initialize()" --> KeycloakServer
    CoreSDK -- "Interacts with DOM for record/replay" <--> WebPageDOM
```

---

### **Epic 1: Core SDK Creation & Abstraction**

**Goal:** To create a self-contained, framework-agnostic SDK that encapsulates ALL business logic, including flow management (CRUD, search), permissions, recording, speech processing, and authentication validation.

#### **User Story 1.1: SDK Scaffolding and Build Process**
*   **Task 1.1.1: Initialize a new project/workspace for the core SDK.**
    *   **Objective:** Create an isolated directory and `package.json` for the SDK.
    *   **Detailed Instructions:** In the repo root, create `packages/core`. `cd` into it and run `npm init -y`. Configure `package.json` with `name: "@digital-assistant/core"`, `main`, `module`, and `types` fields pointing to a `dist/` folder.
    *   **Acceptance Criteria:** The `packages/core` directory and a valid `package.json` exist.
    *   **Dependencies:** None.
*   **Task 1.1.2: Configure a bundler (Webpack) for the SDK.**
    *   **Objective:** Set up Webpack to compile TypeScript into a distributable JavaScript bundle.
    *   **Detailed Instructions:** In `packages/core`, `npm install --save-dev webpack webpack-cli typescript ts-loader`. Create `webpack.config.js` to handle `.ts` files and output a UMD bundle.
    *   **Acceptance Criteria:** `npm run build` in `packages/core` completes without errors and produces a file in the `dist` folder.
    *   **Dependencies:** Task 1.1.1.
*   **Task 1.1.3: Set up TypeScript configuration for the SDK.**
    *   **Objective:** Create a strict `tsconfig.json` that generates type declaration files (`.d.ts`).
    *   **Detailed Instructions:** Create `packages/core/tsconfig.json`. Set `compilerOptions.strict` to `true` and `declaration` to `true`.
    *   **Acceptance Criteria:** The build process generates both `.js` and `.d.ts` files in the `dist` folder.
    *   **Dependencies:** Task 1.1.1.

#### **User Story 1.2: Abstract Flow and Permissions Management Service**
*   **Task 1.2.1: Migrate `FlowService.ts` and `PermissionService.ts`.**
    *   **Objective:** Move the logic for all flow and permission-related HTTP requests into the SDK.
    *   **Detailed Instructions:** Copy `src/services/FlowService.ts` and `src/services/PermissionService.ts` to `packages/core/src/services/`.
    *   **Acceptance Criteria:** The service files exist within the SDK's source directory.
    *   **Dependencies:** US 1.1.
*   **Task 1.2.2: Create a Feature Flag Fetching Service.**
    *   **Objective:** To centralize the fetching of application flags within the SDK.
    *   **Detailed Instructions:** Identify the current method for fetching flags (e.g., a dedicated `/api/flags` endpoint). Create a new `FlagService.ts` in `packages/core/src/services` responsible for making this API call. If flags are returned as part of the user profile data, add this logic to the service that fetches user profiles.
    *   **Acceptance Criteria:** A service exists within the SDK that can fetch the raw feature flag data from the backend.
    *   **Dependencies:** US 1.1.
*   **Task 1.2.3: Create a Central API Client.**
    *   **Objective:** Create a single, reusable Axios instance for all internal SDK services to use.
    *   **Detailed Instructions:** Create `packages/core/src/services/apiClient.ts`. Instantiate Axios. Create an interceptor that reads the JWT from the Redux store (`store.getState().user.token`) and attaches it as an `Authorization: Bearer <token>` header to every request. Refactor the migrated services to use this single client instance.
    *   **Acceptance Criteria:** All services within the SDK use the central client, which automatically handles auth headers.
    *   **Dependencies:** Task 1.2.1, 1.2.2. Will be fully functional after US 1.3 is complete.

#### **User Story 1.3: Internalize and Centralize All Application State (Redux)**
*   **Task 1.3.1: Migrate Redux Dependencies and Core Slices.**
    *   **Objective:** Move the state definition for flows, users, and recordings into the SDK.
    *   **Detailed Instructions:** In `packages/core`, `npm install @reduxjs/toolkit redux`. Copy `flowSlice.ts`, `userSlice.ts`, and `recordingSlice.ts` to `packages/core/src/store/slices`.
    *   **Acceptance Criteria:** Core data slices are now part of the SDK.
    *   **Dependencies:** US 1.1.
*   **Task 1.3.2: Create a `flagsSlice.ts` for Feature Flags.**
    *   **Objective:** To create a dedicated slice in the Redux store to manage the state of feature flags.
    *   **Detailed Instructions:** Create `packages/core/src/store/slices/flagsSlice.ts`. This slice will manage state like `{ flags: { newDashboard: boolean, ... }, status: 'idle' | 'loading' | 'succeeded', error: null }`. Create a `fetchFlags` Redux Thunk that uses the `FlagService` (from US 1.2) to fetch the data and update the state.
    *   **Acceptance Criteria:** The SDK's Redux store now has a slice dedicated to holding and managing feature flags.
    *   **Dependencies:** US 1.2, Task 1.3.1.
*   **Task 1.3.3: Refactor All Redux Thunks.**
    *   **Objective:** Make all Thunks call the SDK's internal services.
    *   **Detailed Instructions:** Go through every Thunk in all migrated slices. Change their `import` statements to point to the SDK's internal services.
    *   **Acceptance Criteria:** No Thunk within the SDK has any dependency on files outside the `packages/core` directory.
    *   **Dependencies:** US 1.2, Task 1.3.2.
*   **Task 1.3.4: Implement the `subscribe` Method.**
    *   **Objective:** Expose a safe way for external UIs to listen to state changes.
    *   **Detailed Instructions:** In the main `DigitalAssistantSDK` class, add a public `subscribe(callback)` method. This method will simply call `this.store.subscribe(callback)` and return the resulting `unsubscribe` function.
    *   **Acceptance Criteria:** A consumer can call `sdk.subscribe()` and receive state updates from the SDK's internal store.
    *   **Dependencies:** Task 1.3.1.

#### **User Story 1.4: Encapsulate the Record/Replay DOM Engine**
*   **Task 1.4.1: Migrate DOM Interaction Logic.**
    *   **Objective:** Move the low-level DOM manipulation code from the content script into dedicated classes.
    *   **Detailed Instructions:** Create `Recorder.ts` and `Replayer.ts` classes in `packages/core/src/engine`. Copy the respective event listening and simulation logic from `src/content/content.ts` into these classes.
    *   **Acceptance Criteria:** Classes for `Recorder` and `Replayer` exist with the core DOM logic.
    *   **Dependencies:** US 1.1.
*   **Task 1.4.2: Connect Engine to Redux.**
    *   **Objective:** Make the engine stateless by driving it entirely with Redux actions and state.
    *   **Detailed Instructions:** The `Recorder`'s constructor should accept the `dispatch` function from the Redux store. When it captures an event, it will `dispatch(recordingSlice.actions.addAction(...))`. The `Replayer` will read the list of actions directly from the state provided by the store.
    *   **Acceptance Criteria:** The engine classes do not hold their own state (e.g., `isRecording` booleans or action arrays).
    *   **Dependencies:** US 1.3, Task 1.4.1.
*   **Task 1.4.3: Expose High-Level Control Methods.**
    *   **Objective:** Create a simple public API to control the recording engine.
    *   **Detailed Instructions:** In the main `DigitalAssistantSDK` class, create methods like `startRecording()`, `stopRecording()`. These methods will not contain engine logic; they will simply dispatch actions to the store (e.g., `dispatch(recordingSlice.actions.start())`).
    *   **Acceptance Criteria:** The engine can be fully controlled via the SDK's public methods.
    *   **Dependencies:** Task 1.4.2.

#### **User Story 1.5: Encapsulate the Speech Processing Engine**
*   **Task 1.5.1: Create a `SpeechService`.**
    *   **Objective:** Abstract the browser's Speech Recognition API into a reusable service.
    *   **Detailed Instructions:** Create `packages/core/src/services/SpeechService.ts`. Move the logic from the `useSpeechToText.ts` hook into this class. It will manage the API instance, event handlers (`onresult`, `onerror`), etc.
    *   **Acceptance Criteria:** A `SpeechService` class exists and encapsulates the Web Speech API.
    *   **Dependencies:** US 1.1.
*   **Task 1.5.2: Integrate Profanity Filtering.**
    *   **Objective:** Ensure all speech results are filtered before being sent to the state.
    *   **Detailed Instructions:** First, migrate `ProfanityService.ts` as part of US 1.2. Then, the `SpeechService`'s `onresult` handler will take the transcript, pass it to the `ProfanityService` for cleaning, and only then dispatch the final result to the Redux store.
    *   **Acceptance Criteria:** Raw, unfiltered transcripts are never placed in the Redux state.
    *   **Dependencies:** US 1.2, Task 1.5.1.
*   **Task 1.5.3: Expose a Clean API.**
    *   **Objective:** Create a simple public API to control the speech engine.
    *   **Detailed Instructions:** In the main `DigitalAssistantSDK` class, create `startDictation()` and `stopDictation()`. These methods will call the corresponding methods on the internal `SpeechService` instance.
    *   **Acceptance Criteria:** The speech engine can be fully controlled via the SDK's public methods.
    *   **Dependencies:** Task 1.5.1, US 1.3.

#### **User Story 1.6: Implement Secure Initialization and Authorization**
*   **Task 1.6.1: Create an `AuthService`.**
    *   **Objective:** Create a dedicated service for validating JWTs.
    *   **Detailed Instructions:** In `packages/core`, run `npm install jwt-decode`. Create `packages/core/src/services/AuthService.ts`. This service will have one primary method, `isTokenValid(token)`, which decodes the token and checks its `exp` claim.
    *   **Acceptance Criteria:** The service can reliably determine if a token is expired.
    *   **Dependencies:** US 1.1.
*   **Task 1.6.2: Implement the Guarded `initialize` Method.**
    *   **Objective:** To create the single entry point that activates the SDK and fetches initial data.
    *   **Detailed Instructions:** Create a public `async initialize({ token })` method. This method will first use the `AuthService` to validate the token. If valid, it will store the token and user info in the Redux state. **Crucially, it will then immediately dispatch the `fetchFlags()` Thunk** to load the application configuration.
    *   **Acceptance Criteria:** The `initialize()` method now also triggers the fetching of feature flags.
    *   **Dependencies:** Task 1.6.1, US 1.3.
*   **Task 1.6.3: Protect All SDK Methods.**
    *   **Objective:** Prevent any SDK functionality from running without successful authentication.
    *   **Detailed Instructions:** Add a guard clause to the beginning of every single public method (except `initialize`). The guard should read from the store: `if (!this.store.getState().user.isAuthenticated) { console.error(...); return; }`.
    *   **Acceptance Criteria:** Calling `sdk.getFlows()` before a successful `initialize()` call does nothing and logs an error.
    *   **Dependencies:** Task 1.6.2.

---

### **Epic 2: UI Application Refactoring & Implementation**

**Goal:** To refactor the entire React application to be a "dumb" presentation layer that relies exclusively on the Core SDK for all its data, state, and business logic, and to provide excellent documentation for developers.

#### **User Story 2.1: Implement Core Application Shell and Authentication**
*   **Task 2.1.1: Clean Up Old Logic and Dependencies.**
    *   **Objective:** To remove all now-redundant code from the React application.
    *   **Detailed Instructions:** Delete the following directories from the React project's `src`: `services`, `store`, `content`, `background`, and relevant `hooks`. Remove SDK-specific dependencies from `package.json`.
    *   **Acceptance Criteria:** The React project fails to build because all business logic and state management are gone.
    *   **Dependencies:** Epic 1 Completed.
*   **Task 2.1.2: Implement Keycloak Login Flow.**
    *   **Objective:** To handle user-facing authentication using the official Keycloak library.
    *   **Detailed Instructions:** Add `keycloak-js` as a dependency to the React app. Create an `AuthProvider` context to initialize Keycloak and expose `isAuthenticated` status and the user's token.
    *   **Acceptance Criteria:** The application can successfully redirect a user to Keycloak, handle the login, and store the token.
    *   **Dependencies:** Task 2.1.1.
*   **Task 2.1.3: Instantiate and Initialize the SDK.**
    *   **Objective:** To create the single SDK instance and "unlock" it with the token from Keycloak.
    *   **Detailed Instructions:** Create an `SdkProvider` context. Instantiate the SDK: `const sdk = new DigitalAssistantSDK();`. In a `useEffect` hook, get the token from the `AuthProvider` and call `sdk.initialize({ token })`.
    *   **Acceptance Criteria:** The SDK is initialized successfully after login.
    *   **Dependencies:** Task 2.1.2.

#### **User Story 2.2: Build the Flow Dashboard**
*   **Task 2.2.1: Create the Dashboard Component and Subscribe to State.**
    *   **Objective:** To create the main view for displaying flows and make it reactive.
    *   **Detailed Instructions:** Create `Dashboard.tsx`. Implement a `useSdkState()` hook that uses `sdk.subscribe()` and `useState` to return the SDK state. Use this hook to get `flows` and `isLoading`.
    *   **Acceptance Criteria:** The component renders and is ready to display data.
    *   **Dependencies:** US 2.1.
*   **Task 2.2.2: Fetch and Display Flow List.**
    *   **Objective:** To trigger data fetching and render the list.
    *   **Detailed Instructions:** In `Dashboard.tsx`, use a `useEffect` hook to call `sdk.getFlows()`. Map over the `flows` array from the state to render each flow item.
    *   **Acceptance Criteria:** A list of flows is displayed.
    *   **Dependencies:** Task 2.2.1.
*   **Task 2.2.3: Implement Search and Deletion.**
    *   **Objective:** To allow users to filter the list and delete flows.
    *   **Detailed Instructions:** An input field's `onChange` handler will call `sdk.setFlowFilter(searchText)`. A "Delete" button's `onClick` handler will call `sdk.deleteFlow(flowId)`.
    *   **Acceptance Criteria:** Users can search for and delete flows.
    *   **Dependencies:** Task 2.2.2.

#### **User Story 2.3: Build the Flow Editor Shell**
*   **Task 2.3.1: Create Editor Component and Load Flow Data.**
    *   **Objective:** To create the view for editing a single flow and load the correct data.
    *   **Detailed Instructions:** Create `FlowEditor.tsx`. Use the router to get the `flowId` from the URL. In a `useEffect`, call `sdk.loadFlowForEditing(flowId)`. Use the `useSdkState` hook to subscribe to the `activeFlow` object in the SDK's state.
    *   **Acceptance Criteria:** Navigating to `/editor/123` loads the data for flow 123 into the SDK's state and displays its name.
    *   **Dependencies:** US 2.1.
*   **Task 2.3.2: Implement Saving.**
    *   **Objective:** To allow a user to persist their changes.
    *   **Detailed Instructions:** Add a "Save" button to the UI. Its `onClick` handler will call `sdk.saveActiveFlow()`. The button can be disabled based on a `isDirty` flag from the SDK's state.
    *   **Acceptance Criteria:** Clicking "Save" triggers the API call within the SDK to update the flow.
    *   **Dependencies:** Task 2.3.1.

#### **User Story 2.4: Integrate Application-Level Features (i18n)**
*   **Task 2.4.1: Confirm i18n is a UI-Layer Concern.**
    *   **Objective:** To ensure that UI-specific libraries are not part of the SDK.
    *   **Detailed Instructions:** Verify that `i18next` and `react-i18next` are dependencies of the main React application, NOT the SDK package.
    *   **Acceptance Criteria:** The SDK has no knowledge of `i18next`.
    *   **Dependencies:** US 2.1.
*   **Task 2.4.2: Implement the Language Selector.**
    *   **Objective:** To allow users to change the UI language.
    *   **Detailed Instructions:** Create a `LanguageSelector.tsx` component. Use the `useTranslation` hook from `react-i18next`. The dropdown's `onChange` handler will call the `i18n.changeLanguage()` function directly. This requires no interaction with the Core SDK.
    *   **Acceptance Criteria:** The UI language changes when a new language is selected.
    *   **Dependencies:** Task 2.4.1.

#### **User Story 2.5: Implement Detailed Flow Step Editing**
*   **Task 2.5.1: Implement Step List Rendering and Modification.**
    *   **Objective:** To display and allow editing of all steps in the active flow.
    *   **Detailed Instructions:** The `FlowEditor.tsx` will map over `activeFlow.steps` from the state. Each step will be a controlled component. Its input fields' `onChange` handlers will call `sdk.updateStep({ index: stepIndex, field: 'selector', value: newValue })` for every change.
    *   **Acceptance Criteria:** Editing a step's properties updates the state in the SDK in real-time.
    *   **Dependencies:** US 2.3.
*   **Task 2.5.2: Implement Step Reordering, Addition, and Deletion.**
    *   **Objective:** To give the user full control over the list of steps.
    *   **Detailed Instructions:** Implement drag-and-drop using a library like `react-beautiful-dnd`; the `onDragEnd` handler calls `sdk.reorderSteps()`. Add "Add Step" and "Delete Step" buttons that call `sdk.addBlankStep()` and `sdk.deleteStep()` respectively.
    *   **Acceptance Criteria:** The user can fully manipulate the list of steps, with all changes managed by the SDK.
    *   **Dependencies:** Task 2.5.1.

#### **User Story 2.6: Build the Permissions and Publishing Interface**
*   **Task 2.6.1: Build the Permissions Modal and Display Data.**
    *   **Objective:** To create the UI for sharing and to display the current permissions.
    *   **Detailed Instructions:** Create a `PermissionsModal.tsx` component. When it opens, it reads the `activeFlow.permissions` list from the SDK's state (via the `useSdkState` hook) and renders it.
    *   **Acceptance Criteria:** The modal displays the correct list of users with whom the flow is shared.
    *   **Dependencies:** US 2.3.
*   **Task 2.6.2: Implement Permission Management.**
    *   **Objective:** To allow users to be added and removed from the permissions list.
    *   **Detailed Instructions:** Add a user search input that calls `sdk.searchUsersForSharing(query)`. Add "Add" and "Remove" buttons that call `sdk.grantPermission()` and `sdk.revokePermission()`. The UI will update automatically as it is subscribed to the state.
    *   **Acceptance Criteria:** A user can successfully grant and revoke access to a flow.
    *   **Dependencies:** Task 2.6.1.
*   **Task 2.6.3: Implement Publishing Status Toggle.**
    *   **Objective:** To allow the user to change the public visibility of the flow.
    *   **Detailed Instructions:** Add a toggle switch to the editor UI. Its state will be bound to `activeFlow.isPublished` from the SDK state. Its `onChange` handler will call `sdk.updateFlowMetadata({ isPublished: newStatus })`.
    *   **Acceptance Criteria:** The user can publish and unpublish a flow.
    *   **Dependencies:** US 2.3.

#### **User Story 2.7: Integrate Speech-to-Text (Dictation) into UI Fields**
*   **Task 2.7.1: Implement the Dictation Control and State.**
    *   **Objective:** To create the microphone button and have it reflect the SDK's dictation state.
    *   **Detailed Instructions:** Create a `MicrophoneButton.tsx` component. It will use the `useSdkState` hook to get the `isDictating` boolean. The button's `onClick` handler will toggle between calling `sdk.startDictation({ targetFieldId: 'unique-id-for-input' })` and `sdk.stopDictation()`.
    *   **Acceptance Criteria:** The microphone button correctly reflects the dictation state and can start/stop the process in the SDK.
    *   **Dependencies:** US 2.3.
*   **Task 2.7.2: Handle Dictation Results.**
    *   **Objective:** To take the final transcript from the SDK and place it in the correct UI input field.
    *   **Detailed Instructions:** The parent component (e.g., `FlowEditor`) will use a `useEffect` hook to watch for changes to `state.speech.finalTranscript`. When it changes, the effect will use the `state.speech.targetFieldId` to identify which step's input needs to be updated, and then call `sdk.updateStep()` with the new value.
    *   **Acceptance Criteria:** After dictation stops, the transcript appears in the correct input field.
    *   **Dependencies:** Task 2.7.1.

#### **User Story 2.8: Implement UI Behavior Based on Feature Flags**
*   **As a developer, I want the UI to alter its rendering and behavior based on the feature flags provided by the SDK.**
*   **Dependencies:** US 2.1.
*   **Tasks:**
    1.  **Task 2.8.1: Access Flags from SDK State.**
        *   **Objective:** To get the flag configuration from the SDK into the UI components.
        *   **Detailed Instructions:** Use the central `useSdkState()` hook (created in US 2.2) to access the `flags` slice from the SDK's state: `const { flags, status } = useSdkState().flags;`.
        *   **Acceptance Criteria:** Components have access to the live flag data and their loading status.
    2.  **Task 2.8.2: Implement Conditional Rendering and Functionality.**
        *   **Objective:** To replace all old flag logic with the new centralized source of truth.
        *   **Detailed Instructions:** Systematically go through the React codebase and find all places where feature flags are used. Replace the old checks with conditions based on the new `flags` object from the SDK state. For example: `{flags.newDashboardEnabled && <NewDashboardComponent />}` or `<button disabled={!flags.canDeleteFlows}>`.
        *   **Acceptance Criteria:** The UI correctly shows/hides features based on the flags provided by the SDK.
    3.  **Task 2.8.3: Handle the Flag Loading State.**
        *   **Objective:** To prevent a "flash of default content" while flags are being fetched after login.
        *   **Detailed Instructions:** In the main `App.tsx` or layout component, check the `status` of the flags slice. If `status === 'loading'` or `status === 'idle'`, render a full-page loader or a skeleton screen. Only render the main application routes and components once `status === 'succeeded'`.
        *   **Acceptance Criteria:** The application waits for flags to be loaded before rendering feature-dependent UI, providing a smooth user experience.

#### **User Story 2.9: Create Comprehensive SDK Documentation**
*   **Task 2.9.1: Annotate All Public Methods with TSDoc.**
    *   **Objective:** To embed documentation directly into the code.
    *   **Detailed Instructions:** In `packages/core/src/index.ts`, add TSDoc comment blocks (`/** ... */`) above the SDK class and every public method, detailing its purpose, params, and return values.
    *   **Acceptance Criteria:** The entire public API surface is documented in the source code.
    *   **Dependencies:** Epic 1 Completed.
*   **Task 2.9.2: Generate a Static API Reference Website.**
    *   **Objective:** To create a browsable HTML version of the API documentation.
    *   **Detailed Instructions:** Add `typedoc` to the SDK's `devDependencies`. Create an `npm run docs` script that runs TypeDoc to parse the TSDoc comments and generate a static HTML website.
    *   **Acceptance Criteria:** A "docs" script generates a complete API reference website.
    *   **Dependencies:** Task 2.8.1.
*   **Task 2.9.3: Write Conceptual "How-To" Guides.**
    *   **Objective:** To explain common usage patterns.
    *   **Detailed Instructions:** Create a `docs` folder. Write Markdown files explaining how to install and initialize the SDK, how to use the `subscribe` method, and how to use the recorder.
    *   **Acceptance Criteria:** At least three conceptual guides are written.
    *   **Dependencies:** Task 2.8.1.

#### **User Story 2.10: Develop a VanillaJS Example and Project README**
*   **Task 2.10.1: Create a High-Quality README Template.**
    *   **Objective:** To make the SDK project welcoming and easy to understand.
    *   **Detailed Instructions:** Create a `README.md` file in `packages/core` that includes a project summary, installation instructions, a minimal Quick Start code example, key features, and a link to the full documentation.
    *   **Acceptance Criteria:** A `README.md` file following this structure is committed.
    *   **Dependencies:** Epic 1 Completed.
*   **Task 2.10.2: Build the VanillaJS Example.**
    *   **Objective:** To prove the SDK is truly framework-agnostic.
    *   **Detailed Instructions:** Create an `examples/vanilla-js/index.html` file. Include the bundled UMD script. Add basic HTML buttons and a `<pre>` tag. Use a second `<script>` tag with plain JavaScript to instantiate the SDK and add event listeners to the buttons that call SDK methods and display the state in the `<pre>` tag.
    *   **Acceptance Criteria:** Opening `index.html` in a browser allows a user to interact with the core SDK features without any frameworks.
    *   **Dependencies:** Epic 1 Completed.

---

### **Project Execution Strategy & Best Practices**
*   **Development Workflow:** Use a **monorepo** structure with `npm` or `yarn workspaces` to manage the UI app and the Core SDK in the same repository. This simplifies local development and dependency management.
*   **Implementation Order:**
    *   **Phase 1 (SDK Foundation):** Build the SDK scaffolding, internalize the Redux store (including the new `flagsSlice`), and abstract the API services (including the `FlagService`).
    *   **Phase 2 (SDK Engines):** Integrate the Speech and Record/Replay engines.
    *   **Phase 3 (SDK Initialization):** Implement the secure `initialize` method, ensuring it now also triggers the fetching of flags.
    *   **Phase 4 (UI Shell & Flags):** Refactor the React app shell. Implement the logic to wait for flags to be loaded before rendering the main UI.
    *   **Phase 5 (UI Features):** Implement each feature one by one, using the flags from the SDK state to control rendering.
    *   **Phase 6 (Documentation):** Complete the documentation and the VanillaJS example.
*   **Testing Strategy:**
    *   **SDK Unit/Integration Tests (Jest):** Add tests for the `flagsSlice` reducer and the `fetchFlags` Thunk (using a mocked API).
    *   **UI Component Tests (React Testing Library):** Test that components correctly render different UI based on mocked flag data passed from a mock SDK.
    *   **End-to-End Tests (Cypress/Playwright):** Create test runs with different flag configurations to ensure entire features appear or disappear as expected.