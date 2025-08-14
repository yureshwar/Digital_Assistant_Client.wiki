# UI and Core Logic Separation Plan

## Epic 1: Core SDK Creation

**Description:** This epic focuses on extracting the core business logic of the UDAN application into a self-contained, framework-agnostic SDK. This SDK will handle everything from recording user interactions to managing authentication and data persistence, without any UI dependencies, as outlined in the `architecture.md`.

### User Story 1.1: Define the Core SDK's Public API

**Description:** As a developer, I want a clearly defined public API for the Core SDK, so that I can easily integrate it into any JavaScript application (React, Angular, Vue, etc.) and access its features. This API will be the public-facing facade of the SDK.

#### Tasks:

*   **Task 1.1.1: Identify Core Services for Extraction**
    *   **Description:** Analyze the existing `src/services` directory and identify all services that encapsulate core business logic. This includes `recordService.ts`, `searchService.ts`, `userService.ts`, `translateService.ts`, `userVote.ts`, and `UDAStorageService.ts`. These services will be moved into the new SDK.
    *   **Dependencies:** None.

*   **Task 1.1.2: Define Service Interfaces and Data Models**
    *   **Description:** For each core service identified, define a clear TypeScript interface that outlines its public methods. For example, the `IRecordService` interface would include methods like `startRecording()`, `stopRecording(flowName: string): Promise<void>`, `getRecording(id: string)` etc. Also, define the data models (e.g., from `src/models`) that are used by these services. These interfaces and models will form the public contract of the SDK.
    *   **Dependencies:** Task 1.1.1.

*   **Task 1.1.3: Design the SDK Initialization and Configuration**
    *   **Description:** Design a comprehensive configuration object for the SDK's `initialize` method. This object should allow consumers to provide all necessary setup information, including authentication details (Keycloak config or a simple userID), feature flags, API endpoints, and callbacks for state changes. Review `src/config/AppConfig.ts`, `AuthDataConfig.ts`, and `UserAuthConfig.ts` to ensure all existing configuration options are covered.
    *   **Dependencies:** None.

*   **Task 1.1.4: Design the State Subscription Model**
    *   **Description:** Instead of directly coupling with React/Redux, the SDK should manage its own internal state (using the existing Redux logic as a base). Design a subscription mechanism (e.g., `sdk.subscribe(callback)` and `sdk.getState()`) that allows the consuming UI application to listen for and react to state changes within the SDK.
    *   **Dependencies:** None.

### User Story 1.2: Implement and Build the Core SDK

**Description:** As a developer, I want a fully implemented, bundled, and tested Core SDK that encapsulates all the business logic, ready to be published and consumed by different UI frameworks.

#### Tasks:

*   **Task 1.2.1: Set Up a New SDK Project Environment**
    *   **Description:** Create a new directory (e.g., `packages/core-sdk`) to house the SDK code. Initialize a `package.json` file with necessary dependencies (like `redux`, `jwt-decode`). Set up a build process using `webpack` or `tsc` to compile the TypeScript code into a distributable format (e.g., UMD or ESM module) and generate type declaration files (`.d.ts`).
    *   **Dependencies:** None.

*   **Task 1.2.2: Migrate and Refactor Core Services**
    *   **Description:** Move the core service files from `src/services` into the new SDK project. Refactor them to be framework-agnostic. This involves removing all direct dependencies on React, React-specific hooks, and any UI-related code. All interactions with the UI should happen through the subscription model defined in Task 1.1.4.
    *   **Dependencies:** Task 1.1.2, Task 1.2.1.

*   **Task 1.2.3: Migrate and Adapt Redux Store**
    *   **Description:** Move the existing Redux logic from `src/redux` into the SDK. The Redux store will become the internal state management engine for the SDK. Ensure that the store is created and managed entirely within the SDK's scope and is not directly exposed.
    *   **Dependencies:** Task 1.2.2.

*   **Task 1.2.4: Implement the Public API Facade**
    *   **Description:** Create a main SDK class or object (e.g., `UdanSDK`) that serves as the single entry point. This facade will expose the public methods (e.g., `initialize`, `getFlows`, `saveFlow`, `subscribe`) which delegate calls to the internal services and Redux store.
    *   **Dependencies:** Task 1.2.3.

*   **Task 1.2.5: Relocate and Adapt Unit Tests**
    *   **Description:** Move the relevant unit tests from `src/__test__` to the SDK project. Adapt these tests to target the new public API of the SDK. Add new tests to ensure all parts of the SDK, including the new subscription model, are working correctly.
    *   **Dependencies:** Task 1.2.4.

## Epic 2: UI Refactoring and Integration

**Description:** This epic covers the work needed to refactor the existing React-based browser extension to consume the newly created Core SDK. This will effectively decouple the UI from the business logic, making the UI layer thinner and easier to manage or replace.

### User Story 2.1: Integrate the Core SDK into the Browser Extension

**Description:** As a developer, I want to replace the direct service calls in the React application with calls to the Core SDK, so that the UI is driven entirely by the SDK's public API and state.

#### Tasks:

*   **Task 2.1.1: Add the Core SDK as a Project Dependency**
    *   **Description:** Once the SDK is built, add it as a local dependency to the main browser extension's `package.json`. This can be done using `npm install file:../packages/core-sdk`.
    *   **Dependencies:** User Story 1.2.

*   **Task 2.1.2: Initialize the SDK in the Application**
    *   **Description:** In the main entry point of the React application (`src/index.tsx` or `src/App.tsx`), instantiate and initialize the `UdanSDK`. Use a React Context or a similar mechanism to make the SDK instance available to all components in the component tree.
    *   **Dependencies:** Task 2.1.1.

*   **Task 2.1.3: Refactor Components to Use the SDK**
    *   **Description:** Go through all the UI components in `src/components`. Replace direct imports and calls to services (`recordService`, `userService`, etc.) with calls to the SDK's methods (e.g., `sdk.startRecording()`). Replace Redux `useSelector` and `useDispatch` hooks with the SDK's `getState()` and `subscribe()` methods to react to state changes.
    *   **Dependencies:** Task 2.1.2.

*   **Task 2.1.4: Remove Redundant Code from UI Project**
    *   **Description:** After all components are refactored, safely delete the now-unused `src/services`, `src/redux`, `src/models`, and `src/__test__` directories from the UI project to finalize the separation.
    *   **Dependencies:** Task 2.1.3.

*   **Task 2.1.5: End-to-End Testing**
    *   **Description:** Perform thorough end-to-end testing of the browser extension to ensure that all features (recording, playback, search, auth, etc.) work as expected with the new SDK-based architecture.
    *   **Dependencies:** Task 2.1.4.

### User Story 2.2: Create a Reference Implementation UI

**Description:** As a developer, I want to build a new, minimal UI application using a different framework (e.g., Vue.js or vanilla JS) that consumes the Core SDK. This will serve as a proof-of-concept and a guide for third-party integrators.

#### Tasks:

*   **Task 2.2.1: Set Up a New Project for the Reference App**
    *   **Description:** Create a new project in a separate directory (e.g., `examples/vanilla-js-example`). This project will not use React.
    *   **Dependencies:** User Story 1.2.

*   **Task 2.2.2: Implement Basic UI and SDK Integration**
    *   **Description:** Create a simple HTML page with JavaScript. Import and initialize the Core SDK. Implement a few basic UI elements (e.g., buttons for "Start Recording" and "Stop Recording", a list to display flows) and wire them up to the SDK's methods and state subscription.
    *   **Dependencies:** Task 2.2.1.

*   **Task 2.2.3: Document the Reference Implementation**
    *   **Description:** Create a `README.md` file for the reference implementation that explains how to run it and how it uses the Core SDK. This will be a crucial resource for customers who want to build their own custom UI.
    *   **Dependencies:** Task 2.2.2.