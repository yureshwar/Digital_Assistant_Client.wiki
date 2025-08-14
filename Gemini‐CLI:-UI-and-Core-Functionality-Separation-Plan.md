
# UI and Core Functionality Separation Plan

This document outlines the epics, user stories, and tasks required to separate the UI from the core functionality of the UDAN application. The goal is to create a framework-agnostic Core SDK that can be integrated into any JavaScript application, and a separate React-based UI application that consumes this SDK.

## Epic 1: Core SDK Creation

**Description:** This epic covers the creation of a new, separate package for the Core SDK. This SDK will encapsulate all the business logic, services, and state management of the application, and will expose a public API for consumption by UI applications.

### User Story 1.1: Create a new, separate package for the Core SDK

**Description:** As a developer, I want to create a new, separate package for the Core SDK so that it can be developed and published independently.

**Tasks:**

*   **Task 1.1.1: Create a new directory for the SDK**
    *   **Description:** Create a new directory `packages/core` at the root of the project. This directory will contain all the source code and configuration files for the Core SDK.
    *   **Dependencies:** None.

*   **Task 1.1.2: Initialize a new `package.json` for the SDK**
    *   **Description:** Create a new `package.json` file inside the `packages/core` directory. This file will define the SDK's name, version, dependencies, and build scripts.
    *   **Dependencies:** Task 1.1.1.

*   **Task 1.1.3: Configure a build process for the SDK**
    *   **Description:** Configure a build process for the SDK using Webpack or Rollup. The build process should compile the TypeScript code, bundle it into a single file, and generate type definitions. The output should be in a `dist` directory inside `packages/core`.
    *   **Dependencies:** Task 1.1.2.

### User Story 1.2: Move all core logic from the main application to the Core SDK

**Description:** As a developer, I want to move all core logic from the main application to the Core SDK.

**Tasks:**

*   **Task 1.2.1: Move all files from `src/services` to `packages/core/src/services`**
    *   **Description:** Move the entire `src/services` directory to `packages/core/src/services`.
    *   **Dependencies:** Task 1.1.1.

*   **Task 1.2.2: Move all files from `src/redux` to `packages/core/src/redux`**
    *   **Description:** Move the entire `src/redux` directory to `packages/core/src/redux`.
    *   **Dependencies:** Task 1.1.1.

*   **Task 1.2.3: Move all files from `src/util` to `packages/core/src/util`**
    *   **Description:** Move the entire `src/util` directory to `packages/core/src/util`.
    *   **Dependencies:** Task 1.1.1.

*   **Task 1.2.4: Move all files from `src/config` to `packages/core/src/config`**
    *   **Description:** Move the entire `src/config` directory to `packages/core/src/config`.
    *   **Dependencies:** Task 1.1.1.

*   **Task 1.2.5: Move all files from `src/models` to `packages/core/src/models`**
    *   **Description:** Move the entire `src/models` directory to `packages/core/src/models`.
    *   **Dependencies:** Task 1.1.1.

*   **Task 1.2.6: Move all files from `src/interfaces` to `packages/core/src/interfaces`**
    *   **Description:** Move the entire `src/interfaces` directory to `packages/core/src/interfaces`.
    *   **Dependencies:** Task 1.1.1.

*   **Task 1.2.7: Move all files from `src/modules` to `packages/core/src/modules`**
    *   **Description:** Move the entire `src/modules` directory to `packages/core/src/modules`.
    *   **Dependencies:** Task 1.1.1.

*   **Task 1.2.8: Update all relative imports within the moved files**
    *   **Description:** After moving all the files, update all the relative import paths within the moved files to point to the correct locations within the SDK.
    *   **Dependencies:** Tasks 1.2.1 to 1.2.7.

### User Story 1.3: Define a clear public API for the Core SDK

**Description:** As a developer, I want to define a clear public API for the Core SDK so that the UI application can interact with it.

**Tasks:**

*   **Task 1.3.1: Create a main entry point for the SDK**
    *   **Description:** Create a new file `packages/core/src/index.ts` that will serve as the main entry point for the SDK.
    *   **Dependencies:** Task 1.1.1.

*   **Task 1.3.2: Expose public API**
    *   **Description:** Expose all necessary functions, classes, and types from the services, redux, and config modules through the `index.ts` file. This will form the public API of the SDK.
    *   **Dependencies:** Task 1.3.1, Task 1.2.8.

*   **Task 1.3.3: Create a facade (optional but recommended)**
    *   **Description:** Create a facade class or object that provides a simplified interface to the SDK's functionality. This will make it easier for consumers to use the SDK and will hide the internal implementation details.
    *   **Dependencies:** Task 1.3.2.

## Epic 2: UI Application Refactoring

**Description:** This epic covers the refactoring of the UI application to use the Core SDK for all its business logic.

### User Story 2.1: Refactor the UI application to use the Core SDK

**Description:** As a developer, I want to refactor the UI application to use the Core SDK for all its business logic.

**Tasks:**

*   **Task 2.1.1: Remove core logic from the UI application**
    *   **Description:** Remove all the directories that were moved to the SDK (`services`, `redux`, `util`, `config`, `models`, `interfaces`, `modules`) from the `src` directory of the UI application.
    *   **Dependencies:** User Story 1.2.

*   **Task 2.1.2: Add the Core SDK as a dependency**
    *   **Description:** Add the Core SDK as a local dependency to the UI application's `package.json` file. You can use `npm link` or a local file path to link the SDK.
    *   **Dependencies:** Task 1.1.2.

*   **Task 2.1.3: Refactor UI components**
    *   **Description:** Refactor all the UI components in `src/components` to import and use the functions and classes from the Core SDK's public API instead of directly accessing the services and redux store.
    *   **Dependencies:** Task 1.3.2, Task 2.1.2.

*   **Task 2.1.4: Refactor the main `App.tsx` file**
    *   **Description:** Refactor the `App.tsx` file to initialize the Core SDK, subscribe to its state updates, and pass the necessary data and functions to the UI components.
    *   **Dependencies:** Task 2.1.3.

### User Story 2.2: Ensure the UI application can be built and run independently

**Description:** As a developer, I want to ensure that the UI application can be built and run independently of the Core SDK's source code.

**Tasks:**

*   **Task 2.2.1: Update the Webpack configuration**
    *   **Description:** Update the Webpack configuration of the UI application to correctly resolve the Core SDK dependency and bundle the application.
    *   **Dependencies:** Task 2.1.2.

*   **Task 2.2.2: Create a unified build script**
    *   **Description:** Create a script in the root `package.json` that first builds the Core SDK and then builds the UI application. This will ensure that the latest version of the SDK is always used by the UI application.
    *   **Dependencies:** Task 1.1.3, Task 2.2.1.

## Epic 3: Documentation and Testing

**Description:** This epic covers the creation of documentation and tests for the Core SDK.

### User Story 3.1: Create documentation for the Core SDK's public API

**Description:** As a developer, I want to have clear documentation for the Core SDK's public API so that other developers can easily use it.

**Tasks:**

*   **Task 3.1.1: Add TSDoc comments**
    *   **Description:** Add TSDoc comments to all the exported functions, classes, and types in the SDK's public API (`packages/core/src/index.ts`).
    *   **Dependencies:** Task 1.3.2.

*   **Task 3.1.2: Generate API documentation**
    *   **Description:** Use a tool like TypeDoc to generate HTML documentation from the TSDoc comments.
    *   **Dependencies:** Task 3.1.1.

### User Story 3.2: Create a comprehensive test suite for the Core SDK

**Description:** As a developer, I want to have a comprehensive test suite for the Core SDK to ensure its correctness and stability.

**Tasks:**

*   **Task 3.2.1: Move existing tests**
    *   **Description:** Move all the existing tests from `src/__test__` to `packages/core/src/__test__`.
    *   **Dependencies:** Task 1.1.1.

*   **Task 3.2.2: Update tests**
    *   **Description:** Update the moved tests to work with the new SDK structure and public API.
    *   **Dependencies:** Task 3.2.1.

*   **Task 3.2.3: Add new tests**
    *   **Description:** Add new unit and integration tests to cover the public API of the SDK.
    *   **Dependencies:** Task 1.3.2.
