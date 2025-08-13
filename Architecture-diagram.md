--

### **1. Current Architecture (Before Refactor)**

This diagram illustrates the current monolithic structure where the UI, state management, and core logic are tightly coupled and dependent on the Chrome Extension APIs.

**Key Characteristics:**
*   **Coupled Logic:** Recording/replaying logic is in the `Content Script`. State management is in the `Background Script`.
*   **Dependency on Chrome APIs:** Communication between the `Popup`, `Background Script`, and `Content Script` relies entirely on `chrome.runtime.sendMessage` and `chrome.tabs.sendMessage`.
*   **Single Point of Failure:** The `Background Script` acts as a central hub for all state and communication, making it complex and difficult to test in isolation.

```mermaid
graph TD
    subgraph Browser
        subgraph "Chrome Extension"
            PopupUI["Popup UI (React)<br/>- UI Components<br/>- Dispatches Redux Actions<br/>- Calls chrome.runtime API"]
            BackgroundScript["Background Script (background.ts)<br/>- **Core State Management (Redux Store)**<br/>- **Authentication Logic**<br/>- Central Message Hub"]
            ContentScript["Content Script (content.ts)<br/>- **Recording Logic (DOM Listeners)**<br/>- **Replaying Logic (DOM Simulation)**"]
        end

        WebPageDOM["Web Page (Target)"]
    end

    subgraph "External Services"
        Keycloak["Keycloak Auth"]
    end

    %% --- Interactions ---
    User --> PopupUI
    User --> WebPageDOM

    PopupUI -- "sends commands via<br/>chrome.runtime.sendMessage" --> BackgroundScript
    BackgroundScript -- "manages state for" --> PopupUI
    
    BackgroundScript -- "sends commands via<br/>chrome.tabs.sendMessage" --> ContentScript
    ContentScript -- "sends captured actions via<br/>chrome.runtime.sendMessage" --> BackgroundScript

    ContentScript -- "Adds Listeners & Simulates Clicks" <--> WebPageDOM
    
    BackgroundScript -- "Validates Token" --> Keycloak

    %% --- Styling ---
    style BackgroundScript fill:#f8d7da,stroke:#721c24
    style ContentScript fill:#f8d7da,stroke:#721c24
```

---

### **2. Proposed Architecture (After Refactor)**

This diagram shows the new, decoupled architecture. The core logic is encapsulated within a self-contained, framework-agnostic SDK.

**Key Characteristics:**
*   **Separation of Concerns:** The new **Core SDK** is a black box that handles all business logic. The UI's only job is to call SDK methods and display the state it receives.
*   **Framework-Agnostic:** The SDK has zero dependencies on React or Chrome APIs. It can be used in a browser extension, a standard web app (Angular, Vue), or even a Node.js environment for testing.
*   **Clear API Contract:** The UI interacts with the SDK through a clean, well-defined public API (`initialize`, `startRecording`, `subscribe`, etc.), making integration and testing straightforward.

```mermaid
graph TD
    subgraph Browser
        WebPageDOM["Web Page (Target)"]
        
        subgraph "Consuming Application (e.g., Chrome Extension)"
            ReactUI["React UI (or any JS Framework)<br/>- UI Components<br/>- **Calls SDK Methods**<br/>- **Subscribes to SDK State**"]
        end
    end

    subgraph "Framework-Agnostic Library"
        CoreSDK["**Core SDK (@digital-assistant/core)**<br/><br/>- **Public API** (start, stop, play, initialize, subscribe)<br/>- Recorder Module<br/>- Replayer Module<br/>- AuthService (JWT)<br/>- **Internal Redux Store**"]
    end
    
    subgraph "External Services"
        Keycloak["Keycloak Auth"]
    end

    %% --- Interactions ---
    User --> ReactUI
    User --> WebPageDOM

    ReactUI -- "Instantiates & Calls SDK Methods<br/>e.g., sdk.startRecording()" --> CoreSDK
    CoreSDK -- "Publishes State Updates via<br/>subscribe(callback)" --> ReactUI
    
    CoreSDK -- "Adds Listeners & Simulates Clicks" <--> WebPageDOM
    CoreSDK -- "Validates Token during<br/>initialize()" --> Keycloak
    
    %% --- Styling ---
    style CoreSDK fill:#d4edda,stroke:#155724,stroke-width:2px,color:#155724