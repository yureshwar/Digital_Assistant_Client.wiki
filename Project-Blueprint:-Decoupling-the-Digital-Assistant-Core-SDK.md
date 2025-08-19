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

### **Epic 1: Core SDK Abstraction & Encapsulation**

#### **Elaboration and Goal**

The primary goal of this Epic is to perform a major architectural refactoring by decoupling the "brain" of the application from its "face." Currently, the core business logic, data fetching, state management, and specialized functionalities (like recording and speech processing) are deeply intertwined with the React UI components and browser extension APIs. This makes the application difficult to test, maintain, and reuse.

This Epic will create a new, distinct entity: the **`@digital-assistant/core` SDK**. This SDK will be a pure TypeScript library, completely independent of React, Chrome APIs, or any other UI framework. It will act as a self-contained "engine" that handles every aspect of the application's functionality.

#### **Rationale and Business Value**

*   **Reusability:** The created SDK can be used to power other applications in the future. A new Vue.js or Angular frontend could be built by simply integrating this SDK, drastically reducing development time for new products.
*   **Maintainability:** By creating a clear separation, developers can work on the UI and the core logic independently. A change in the look and feel of a button (UI) will have zero risk of breaking the flow deletion logic (SDK), and vice-versa.
*   **Testability:** A pure TypeScript library is infinitely easier to test than a UI component. We can write comprehensive unit and integration tests for every service, reducer, and action within the SDK, leading to a much more robust and reliable system.
*   **Clear Ownership:** This architecture allows for clear team ownership. A "platform" or "core" team can own and enhance the SDK, while multiple "product" or "UI" teams can consume it.

#### **Scope of Work**

This Epic covers the complete migration of the following areas into the new SDK:
*   All communication with the backend API.
*   The entire Redux store, which will become the SDK's internal state machine.
*   The logic for recording and replaying DOM events.
*   The logic for speech-to-text and profanity filtering.
*   The management and fetching of feature flags.
*   The logic for validating authentication tokens to secure the SDK's operations.

By the end of this Epic, we will have a fully functional, distributable, and testable library that encapsulates the entire power of the Digital Assistant application, ready to be "plugged into" any JavaScript front-end.

---

### **User Stories for Epic 1**

#### **User Story 1.1: SDK Scaffolding and Build Process**

*   **Story:** As a developer, I want to set up a dedicated project structure and build process for the core SDK, so that it can be developed, versioned, and distributed as an independent package.

*   **Elaboration and Strategic Importance:** This user story represents the foundational architectural work for the entire project. It's about creating the professional "factory" before we start manufacturing the "product" (the SDK's features). The goal is to carve out a piece of our existing monolithic application and give it its own identity, lifecycle, and set of tools. This involves transforming the repository into a monorepo, giving the SDK its own `package.json` to declare its independence, and establishing a robust build process that handles transpilation, bundling into multiple module formats (UMD and ESM), and generating TypeScript declaration files (`.d.ts`) for a superior developer experience.

*   **Desired Outcome:** Upon completion, no application logic will have been migrated yet. However, we will have successfully created a functional, professional-grade library scaffolding. We will be able to write code inside the SDK's source, run `npm run build`, and see correctly bundled JavaScript files and their corresponding type definitions appear in a `dist` folder. This foundational work enables all subsequent user stories.

*   **Task Breakdown for User Story 1.1:**
    *   **Task 1.1.1: Initialize a Monorepo and SDK Workspace**
        *   **Objective:** To create a formal project structure to house multiple packages and establish the SDK's own identity with a `package.json` file.
        *   **Detailed Information:** Configure the root `package.json` for npm/yarn workspaces. Create a `packages/core` directory. `cd` into it, run `npm init -y`, and configure the new `package.json` with the name `@digital-assistant/core` and `main`, `module`, and `types` fields pointing to a `dist/` folder. Create a `packages/core/src` directory.
        *   **Dependencies:** None.
        *   **Acceptance Criteria:** The root is configured for workspaces, and the `packages/core/src` directory and a valid `package.json` exist.
    *   **Task 1.1.2: Configure TypeScript for the SDK**
        *   **Objective:** To create a dedicated `tsconfig.json` for the SDK that enforces strict coding standards and generates type declaration files (`.d.ts`).
        *   **Detailed Information:** Create `packages/core/tsconfig.json`. Set `compilerOptions.strict` to `true` and `declaration` to `true` to ensure code quality and generate the necessary type files for consumers.
        *   **Dependencies:** Task 1.1.1.
        *   **Acceptance Criteria:** The `tsconfig.json` file is created with the specified configuration.
    *   **Task 1.1.3: Configure Webpack for SDK Bundling**
        *   **Objective:** To set up Webpack to bundle all SDK TypeScript files into multiple distributable JavaScript formats.
        *   **Detailed Information:** In `packages/core`, install `webpack`, `webpack-cli`, and `ts-loader`. Create `webpack.config.js`. Configure it to use `ts-loader` for `.ts` files and to output both a UMD bundle (`index.umd.js`) for maximum compatibility and an ESM bundle (`index.mjs`) for modern applications.
        *   **Dependencies:** Task 1.1.1, 1.1.2.
        *   **Acceptance Criteria:** `npm run build` generates `index.umd.js`, `index.mjs`, and their corresponding `.d.ts` files in the `dist` directory.
    *   **Task 1.1.4: Implement Code Linting and Formatting**
        *   **Objective:** To enforce a consistent code style and automatically catch common bugs and errors.
        *   **Detailed Information:** Install and configure ESLint and Prettier for TypeScript in the `packages/core` directory. Add `lint` and `format` scripts to the SDK's `package.json` to automate code quality checks.
        *   **Dependencies:** Task 1.1.1.
        *   **Acceptance Criteria:** `npm run lint` checks for code quality issues, and `npm run format` automatically formats all code.

#### **User Story 1.2: API Service Layer Abstraction**

*   **Story:** As a developer, I want to move all backend HTTP request logic (for Flows, Permissions, and Flags) into the SDK, so that the SDK is the single gateway for all backend communication, ensuring consistency and security.

*   **Elaboration and Strategic Importance:** This user story consolidates all backend interactions into a single, controlled layer within the SDK. By removing data fetching from the UI, we make the UI simpler and more resilient to API changes. It also enhances security by ensuring that all requests pass through a single, authenticated client that properly manages the user's JWT. This layer becomes the testable, maintainable contract between the frontend and the backend.

*   **Desired Outcome:** The SDK will contain a complete set of services for interacting with the backend API. The UI application will no longer contain any `axios` or `fetch` calls. The SDK will be capable of fetching flows, managing permissions, and retrieving feature flags, all with automatic and secure handling of authentication tokens.

*   **Task Breakdown for User Story 1.2:**
    *   **Task 1.2.1: Migrate Data Services**
        *   **Objective:** To move all HTTP request logic for flows, permissions, and feature flags into the SDK.
        *   **Detailed Information:** Copy `FlowService.ts`, `PermissionService.ts`, and the service/logic responsible for fetching feature flags from the React app's `src/services` to a new `packages/core/src/services` directory.
        *   **Dependencies:** US 1.1.
        *   **Acceptance Criteria:** The service files exist within the SDK's source directory, ready to be refactored.
    *   **Task 1.2.2: Create a Central API Client**
        *   **Objective:** To create a single, reusable Axios instance that automatically handles authentication for all internal SDK services.
        *   **Detailed Information:** Create `packages/core/src/services/apiClient.ts`. Instantiate Axios. Create an interceptor that reads the JWT from the Redux store (`store.getState().user.token`) and attaches it as an `Authorization: Bearer <token>` header to every request. Refactor the migrated services to use this single client instance.
        *   **Dependencies:** Task 1.2.1. Will be fully functional after US 1.3.
        *   **Acceptance Criteria:** All services within the SDK use the central client, and all outgoing requests are automatically authenticated.

#### **User Story 1.3: Centralized State Management**

*   **Story:** As a developer, I want to internalize the entire Redux store, including all slices and thunks, within the SDK, so that there is a single, predictable source of truth for all application data, which can be subscribed to by any UI.

*   **Elaboration and Strategic Importance:** This is the heart of the refactoring. By moving the Redux store into the SDK, we transform the SDK from a simple collection of services into a true stateful application engine. The UI becomes a "dumb" view that simply reflects the state managed by the SDK. This pattern makes the entire application's data flow predictable and easy to debug. It also allows any UI framework to connect to the SDK and stay in sync through a simple subscription model.

*   **Desired Outcome:** The SDK will have its own fully functional, self-contained Redux store. This store will manage all application state, including flows, users, permissions, feature flags, and recording status. The SDK will expose a single `subscribe` method, allowing any consumer to receive real-time updates whenever the state changes.

*   **Task Breakdown for User Story 1.3:**
    *   **Task 1.3.1: Migrate Redux Dependencies and Core Slices**
        *   **Objective:** To move the state definition for flows, users, and recordings into the SDK.
        *   **Detailed Information:** In `packages/core`, run `npm install @reduxjs/toolkit redux`. Copy `flowSlice.ts`, `userSlice.ts`, and `recordingSlice.ts` to `packages/core/src/store/slices`.
        *   **Dependencies:** US 1.1.
        *   **Acceptance Criteria:** Core data slices are now part of the SDK.
    *   **Task 1.3.2: Create a `flagsSlice.ts` for Feature Flags**
        *   **Objective:** To create a dedicated slice in the Redux store to manage the state of feature flags.
        *   **Detailed Information:** Create `packages/core/src/store/slices/flagsSlice.ts`. This slice will manage state like `{ flags: {}, status: 'idle' | 'loading' | 'succeeded' }`. Create a `fetchFlags` Redux Thunk that uses the `FlagService`.
        *   **Dependencies:** US 1.2, Task 1.3.1.
        *   **Acceptance Criteria:** The SDK's Redux store now has a slice dedicated to holding and managing feature flags.
    *   **Task 1.3.3: Refactor All Redux Thunks**
        *   **Objective:** To make all Thunks call the SDK's internal services.
        *   **Detailed Information:** Go through every Thunk in all slices. Change their `import` statements to point to the services migrated in US 1.2.
        *   **Dependencies:** US 1.2, Task 1.3.2.
        *   **Acceptance Criteria:** No Thunk within the SDK has any dependency on files outside the `packages/core` directory.
    *   **Task 1.3.4: Implement the `subscribe` Method**
        *   **Objective:** To expose a safe way for external UIs to listen to state changes.
        *   **Detailed Information:** In the main `DigitalAssistantSDK` class, add a public `subscribe(callback)` method that calls the internal store's `subscribe` method and returns the resulting `unsubscribe` function.
        *   **Dependencies:** Task 1.3.1.
        *   **Acceptance Criteria:** A consumer can call `sdk.subscribe()` and receive state updates from the SDK's internal store.

---

### **Epic 2: UI Application Refactoring & Implementation**

#### **Elaboration and Goal**

The goal of this Epic is to transform the existing React application from a complex, monolithic system into a lightweight, "dumb" presentation layer. After Epic 1 has created the powerful Core SDK, this Epic will systematically remove all the old, duplicated logic from the UI and replace it with direct calls to the SDK. The UI's sole responsibilities will be to render the state provided by the SDK and to call SDK methods in response to user interactions. This Epic also covers the user-facing login flow, which is inherently a UI concern.

#### **User Story 2.1: Core Application Shell and Authentication**

*   **Story:** As a developer, I want to refactor the application's entry point to handle the user-facing login flow and to initialize the Core SDK, so that the application has a secure and robust foundation.
*   **Elaboration and Strategic Importance:** This is the critical first step in rewiring the application. It involves cleaning out the old, now-redundant code and establishing the new pattern of interaction: the UI handles the login, gets a token, and uses that token to "unlock" the SDK. This creates a clear boundary of responsibility and sets the stage for rebuilding all other features on top of this new foundation.
*   **Desired Outcome:** A minimal but functional application shell that can successfully authenticate a user via Keycloak, use the resulting token to initialize the Core SDK, and provide the SDK instance to all child components via a React Context.
*   **Task Breakdown for User Story 2.1:**
    *   **Task 2.1.1: Clean Up Old Logic and Dependencies**
        *   **Objective:** To remove all now-redundant code from the React application.
        *   **Detailed Information:** Delete the `services`, `store`, `content`, `background`, and relevant `hooks` directories from the React project's `src`. Remove SDK-specific dependencies from `package.json`.
        *   **Dependencies:** Epic 1 Completed.
        *   **Acceptance Criteria:** The React project fails to build because all business logic and state management are gone.
    *   **Task 2.1.2: Implement Keycloak Login Flow**
        *   **Objective:** To handle user-facing authentication.
        *   **Detailed Information:** Add `keycloak-js` to the React app. Create an `AuthProvider` context to initialize Keycloak and expose `isAuthenticated` status and the user's token.
        *   **Dependencies:** Task 2.1.1.
        *   **Acceptance Criteria:** The application can successfully handle login and store the token.
    *   **Task 2.1.3: Instantiate and Initialize the SDK**
        *   **Objective:** To create the single SDK instance and "unlock" it with the token.
        *   **Detailed Information:** Create an `SdkProvider` context. Instantiate the SDK: `const sdk = new DigitalAssistantSDK();`. In a `useEffect` hook, get the token from the `AuthProvider` and call `sdk.initialize({ token })`.
        *   **Dependencies:** Task 2.1.2.
        *   **Acceptance Criteria:** The SDK is initialized successfully after login.

---

### **Epic 3: Developer Experience & SDK Consumability**

#### **Elaboration and Goal**

The goal of this Epic is to ensure the newly created Core SDK is not just functional but also highly usable and understandable for any developer who needs to integrate with it. A powerful library without good documentation has limited value. This Epic focuses on creating a great developer experience through comprehensive documentation, clear examples, and a welcoming entry point for new developers. This work is critical for driving adoption and ensuring the SDK can be successfully used by other teams or customers in the future.

#### **User Story 3.1: Comprehensive SDK Documentation**

*   **Story:** As a developer wanting to use the SDK, I need clear, comprehensive documentation so I can understand its architecture, API, and usage patterns.
*   **Elaboration and Strategic Importance:** This user story creates the official reference and guide for the SDK. By embedding documentation in the code (TSDoc), we ensure it stays up-to-date. By generating a static website, we make it easily accessible. By writing conceptual guides, we bridge the gap between knowing what a function does and knowing how to solve a real-world problem with it.
*   **Desired Outcome:** A complete, professional documentation suite, including a browsable API reference website and several Markdown guides covering key concepts.
*   **Task Breakdown for User Story 3.1:**
    *   **Task 3.1.1: Annotate All Public Methods with TSDoc**
        *   **Objective:** To embed documentation directly into the code.
        *   **Detailed Information:** In `packages/core/src/index.ts`, add TSDoc comment blocks (`/** ... */`) above the SDK class and every public method, detailing its purpose, params, and return values.
        *   **Dependencies:** Epic 1 Completed.
        *   **Acceptance Criteria:** The entire public API surface is documented in the source code.
    *   **Task 3.1.2: Generate a Static API Reference Website**
        *   **Objective:** To create a browsable HTML version of the API documentation.
        *   **Detailed Information:** Add `typedoc` to the SDK's `devDependencies`. Create an `npm run docs` script that runs TypeDoc to parse the TSDoc comments and generate a static HTML website.
        *   **Dependencies:** Task 3.1.1.
        *   **Acceptance Criteria:** A "docs" script generates a complete API reference website.
    *   **Task 3.1.3: Write Conceptual "How-To" Guides**
        *   **Objective:** To explain common usage patterns.
        *   **Detailed Information:** Create a `docs` folder. Write Markdown files explaining how to install and initialize the SDK, how to use the `subscribe` method, and how to use the recorder.
        *   **Dependencies:** Task 3.1.1.
        *   **Acceptance Criteria:** At least three conceptual guides are written.

---

### **Epic 4: Quality Assurance & Testing Strategy**

#### **Elaboration and Goal**

The goal of this Epic is to build confidence in the newly refactored system by establishing a robust, modern testing strategy. This ensures that the Core SDK is reliable and that the UI application correctly integrates with it. By creating a comprehensive test suite, we can prevent future regressions, refactor with confidence, and guarantee that the final product is more maintainable and stable than the original.

#### **User Story 4.1: Core SDK Unit and Integration Testing**

*   **Story:** As a developer on the core team, I need a comprehensive suite of automated tests for the SDK, so that I can verify its correctness and prevent regressions.
*   **Elaboration and Strategic Importance:** This is the most critical part of the testing strategy. Because the SDK is pure TypeScript with no UI, it is highly testable. A strong test suite at this level provides the biggest return on investment, catching bugs early before they ever reach the UI.
*   **Desired Outcome:** A high-coverage test suite that runs automatically, giving the team confidence to make changes to the SDK.
*   **Task Breakdown for User Story 4.1:**
    *   **Task 4.1.1: Set Up the Jest Testing Framework**
        *   **Objective:** To configure the Jest test runner for the SDK.
        *   **Detailed Information:** In `packages/core`, install `jest`, `ts-jest`, and `@types/jest`. Create a `jest.config.js` file configured to use `ts-jest` for running tests written in TypeScript.
        *   **Dependencies:** US 1.1.
        *   **Acceptance Criteria:** Running `npm test` successfully executes test files.
    *   **Task 4.1.2: Write Unit Tests for Reducers and Services**
        *   **Objective:** To test the individual "pure" parts of the SDK in isolation.
        *   **Detailed Information:** For each Redux slice, write a test file that calls the reducer with various actions and asserts that the new state is correct. For each service (e.g., `FlowService`), use a mocking library like `axios-mock-adapter` to mock the HTTP requests and test that the service handles success and error responses correctly.
        *   **Dependencies:** US 1.2, US 1.3, Task 4.1.1.
        *   **Acceptance Criteria:** All reducers and service methods have corresponding unit tests.
    *   **Task 4.1.3: Write Integration Tests for Redux Thunks**
        *   **Objective:** To test that asynchronous actions correctly interact with the mocked services and dispatch the right Redux actions.
        *   **Detailed Information:** For each Thunk (e.g., `fetchFlows`), write a test that dispatches the Thunk. Use the mocked API from the previous task. Assert that the `pending`, `fulfilled`, and/or `rejected` actions are dispatched to the store with the correct payloads.
        *   **Dependencies:** Task 4.1.2.
        *   **Acceptance Criteria:** All major Redux Thunks are covered by integration tests.