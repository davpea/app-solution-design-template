# Solution Architecture Document: \[App Name\]

> **Purpose:** This document serves as the single source of truth for designing, building, and maintaining **\[App Name\]** using the **Model-View-ViewModel (MVVM)** architecture. It is structured to provide clear, unambiguous context for both human developers and AI coding assistants.

## 1. Executive Summary & Project Scope

* **App Name:** \[e.g., FocusFlow\]

* **Bundle Identifier:** \[e.g., com.yourcompany.focusflow\]

* **Core Value Proposition:** \[1–2 sentences describing what the app does and the problem it solves.\]

* **Target Audience:** \[e.g., Remote workers, students, fitness enthusiasts\]

* **Supported Platforms:** \[e.g., iOS (iPhone), iPadOS, watchOS, macOS (Designed for iPad)\]

* **In-Scope (MVP):**

  * \[Feature 1\]

  * \[Feature 2\]

* **Out-of-Scope (Post-MVP):**

  * \[Feature 3\]

## 2. AI Coding Assistant Directives (MVVM Guardrails)

*Use this section to instruct AI assistants (e.g., Cursor, Copilot, Claude) on strict MVVM and Swift coding standards so they do not hallucinate outdated APIs or mix business logic into Views.*

* **Architecture Enforcement (MVVM):**

  * **Views** must be lightweight, declarative SwiftUI structs. They **must not** contain business logic, direct networking calls, or database queries.

  * **ViewModels** must be `@Observable` final classes (marked `@MainActor` when mutating UI state). They own view state, handle user intents/actions, and communicate with Services/Repositories.

  * **Models** must be pure data structures (`struct` or `@Model` for SwiftData) with no UI or SwiftUI imports.

* **Language & Concurrency:** Use Swift \[e.g., 6.0\] with strict concurrency checking. Always use `async`/`await` and `@MainActor` where appropriate. Do **not** use Combine or completion handlers unless wrapping legacy Apple APIs.

* **UI Framework:** Use **SwiftUI** exclusively (or specify where UIKit `UIViewRepresentable` is permitted).

* **State Management:** Use the Observation framework (`@Observable`, `@State`, `@Bindable`, `@Environment`) instead of legacy `ObservableObject` / `@StateObject` / `@Published`.

* **Dependency Policy:** Prefer native Apple frameworks. Do **not** introduce third-party packages unless explicitly listed in Section 3.

* The ArchitectureDocs/ folder to be used for all markdown documents.

* **Code Style & Naming:**

  * Follow [Swift API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/).

  * Follow Apple Human Interface guidelines for the look and feel of the app found here https://developer.apple.com/design/human-interface-guidelines

  * Name files consistently by role: `[Feature]View.swift`, `[Feature]ViewModel.swift`, `[Entity]Service.swift`.

  * Keep views small and composable; extract subviews when a `body` exceeds \~50 lines.

  * Write SwiftUI `#Preview` macros for every view using mock ViewModels/Services.

  * Create comments at the start of each code block to explain what it does.

## 3. Technology Stack & Environment

* **Minimum Deployment Target:** \[e.g., iOS 17.0 / iOS 18.0\]

* **Xcode Version:** \[e.g., Xcode 16.x\]

* **Swift Version:** \[e.g., Swift 6.0\]

* **Dependency Manager:** Swift Package Manager (SPM)

* **Approved Third-Party Dependencies:**

  * `[Package Name]` – \[Version\] – \[Purpose, e.g., TelemetryDeck for analytics\]

* **Backend / BaaS:** \[e.g., Custom REST API, Supabase, Firebase, CloudKit, or Local-Only\]

## 4. MVVM Architecture & Xcode Project Structure

### 4.1 MVVM Responsibilities & Data Flow

* **Pattern:** Model-View-ViewModel (MVVM) with a Service/Repository layer.

* **Layer Responsibilities:**

  * **Model:** Defines domain entities, DTOs, and persistence schemas.

  * **View (SwiftUI):** Observes the ViewModel, renders UI state (loading, loaded, empty, error), and forwards user actions (button taps, form submissions) to the ViewModel.

  * **ViewModel:** Transforms Models into view-ready state, executes business logic via injected Services, and handles error mapping.

  * **Services / Repositories:** Encapsulate external I/O (Networking, SwiftData, Keychain, StoreKit) behind Swift protocols for testability.

* **Data Flow:** `View` —*(User Action)*→ `ViewModel` —*(Async Call)*→ `Service/Repository` —*(Data)*→ `Model` → `ViewModel` *(Updates `@Observable` State)* → `View` *(Re-renders)*

* **Dependency Injection:** Constructor injection into ViewModels using Swift protocols (e.g., `init(itemService: ItemServiceProtocol)`), with a centralized `AppContainer` or SwiftUI `@Environment` providing concrete instances at the app root.

### 4.2 Project Folder Structure

*Organize your Xcode project using **Feature-Based MVVM** (using Xcode Folders so the disk layout mirrors the Project Navigator). This keeps related Views and ViewModels together and helps AI assistants quickly locate context.*

```
AppName.xcodeproj
└── AppName/
    ├── App/
    │   ├── AppNameApp.swift              # @main entry point, root navigation & DI setup
    │   ├── AppContainer.swift            # Dependency Injection container (Services & Repositories)
    │   └── AppDelegate.swift             # (Optional) Push notifications / lifecycle hooks
    │
    ├── Models/                           # Shared Domain Models & Persistence Schemas
    │   ├── Item.swift                    # Core model / SwiftData @Model
    │   ├── User.swift
    │   └── AppError.swift                # Centralized LocalizedError enum
    │
    ├── Services/                         # Data & External I/O Layer (Protocol + Implementation)
    │   ├── Networking/
    │   │   ├── APIClient.swift
    │   │   ├── Endpoint.swift
    │   │   └── NetworkError.swift
    │   ├── Persistence/
    │   │   ├── PersistenceManager.swift  # SwiftData ModelContainer setup
    │   │   └── KeychainService.swift
    │   └── ItemService.swift             # ItemServiceProtocol + ItemService + MockItemService
    │
    ├── Features/                         # Feature-based MVVM Modules
    │   ├── Onboarding/
    │   │   ├── OnboardingView.swift      # SwiftUI View
    │   │   ├── OnboardingViewModel.swift # @Observable ViewModel
    │   │   └── Components/               # Subviews specific to Onboarding
    │   │       └── OnboardingStepCard.swift
    │   │
    │   ├── Dashboard/
    │   │   ├── DashboardView.swift
    │   │   ├── DashboardViewModel.swift
    │   │   └── Components/
    │   │       └── ItemRowView.swift
    │   │
    │   └── Settings/
    │       ├── SettingsView.swift
    │       └── SettingsViewModel.swift
    │
    ├── Core/                             # Shared UI & Utilities
    │   ├── DesignSystem/
    │   │   ├── Colors.swift              # Semantic color tokens
    │   │   ├── Typography.swift          # Font styles
    │   │   └── Components/               # Reusable global UI (PrimaryButton, EmptyStateView)
    │   ├── Navigation/
    │   │   └── Router.swift              # @Observable NavigationPath router & Route enum
    │   └── Extensions/
    │       ├── Date+Formatting.swift
    │       └── View+Modifiers.swift
    │
    └── Resources/
        ├── Assets.xcassets               # AppIcon, Color Sets, Images
        ├── Localizable.xcstrings         # String Catalog
        ├── Info.plist                    # Permissions & configuration
        └── PrivacyInfo.xcprivacy         # App Store Privacy Manifest

AppNameTests/                             # Unit Tests (Swift Testing)
├── ViewModels/
│   ├── DashboardViewModelTests.swift
│   └── OnboardingViewModelTests.swift
├── Services/
│   └── ItemServiceTests.swift
└── Mocks/
    └── MockItemService.swift

AppNameUITests/                           # UI Tests (XCTest)
└── CriticalFlowsUITests.swift

ArchitectureDocs/
```

## 5. Core Features & User Flows

*Break down each feature into actionable MVVM specifications.*

### Feature 1: \[e.g., User Authentication / Onboarding\]

* **User Story:** As a \[user\], I want to \[action\] so that \[benefit\].

* **Views & ViewModels:** `OnboardingView` + `OnboardingViewModel`

* **ViewModel State:** `enum ViewState { case idle, loading, error(String) }`, `var email: String`

* **Key Interactions & Edge Cases:**

  * \[e.g., Handle network offline state gracefully\]

  * \[e.g., Validate email format in ViewModel before enabling submit button\]

### Feature 2: \[e.g., Main Dashboard\]

* **User Story:** ...

* **Views & ViewModels:** `DashboardView` + `DashboardViewModel`

* **ViewModel State:** ...

* **Key Interactions & Edge Cases:** ...

## 6. Data Layer & Persistence

### 6.1 Local Storage Strategy

* **Primary Database:** \[e.g., SwiftData / Core Data / SQLite (GRDB)\]

* **Simple Preferences:** `UserDefaults` / `@AppStorage` (list keys below)

* **Secure Storage:** iOS Keychain (for auth tokens, API keys)

* **Cloud Sync:** \[e.g., CloudKit via SwiftData, or None\]

### 6.2 Data Models (Schemas)

*Define exact properties, types, and relationships so AI can generate models accurately.*

#### `Item` (Example)

| Property | Type | Constraints / Notes | 
| ----- | ----- | ----- | 
| `id` | `UUID` | Primary Key / Unique | 
| `title` | `String` | Required, max 100 chars | 
| `isCompleted` | `Bool` | Default: `false` | 
| `createdAt` | `Date` | Default: `.now` | 
| `category` | `Category?` | Relationship (Many-to-One, delete rule: nullify) | 

## 7. Networking & External APIs

*(Skip or mark N/A if the app is 100% offline/local.)*

* **Base URL(s):**

  * Development: `https://dev.api.example.com/v1`

  * Production: `https://api.example.com/v1`

* **Authentication Method:** \[e.g., Bearer JWT in `Authorization` header, refresh token flow\]

* **Serialization:** `Codable` with `JSONDecoder` (`.convertFromSnakeCase`, `.iso8601`)

* **Key Endpoints:**

| Method | Endpoint | Request Body / Params | Response DTO | Notes | 
| ----- | ----- | ----- | ----- | ----- | 
| `GET` | `/items` | `?page=1&limit=20` | `[ItemDTO]` | Requires Auth | 
| `POST` | `/items` | `CreateItemRequest` | `ItemDTO` | Returns `201 Created` | 

## 8. UI/UX, Navigation & Design System

### 8.1 Navigation Architecture

* **Root Navigation:** \[e.g., `TabView` with 3 tabs: Home, Search, Profile\]

* **In-Tab Navigation:** `NavigationStack` driven by a type-safe `@Observable` `Router` / `NavigationPath` enum.

* **Modals & Sheets:** \[e.g., `.sheet` for creation flows, `.fullScreenCover` for onboarding\]

* **Deep Linking:** \[e.g., Universal Links / Custom URL Scheme `appname://item/{id}`\]

### 8.2 Design System Tokens

* **Color Palette:** \[Define semantic names in `Assets.xcassets`: `BrandPrimary`, `SurfaceBackground`, `TextPrimary`, `TextSecondary` — supporting Light & Dark Mode\]

* **Typography:** \[e.g., Native SF Pro using Dynamic Type styles: `.largeTitle`, `.headline`, `.body`, `.caption`\]

* **Spacing & Layout:** \[e.g., 4pt/8pt grid system, standard horizontal padding `16pt`, corner radius `12pt`\]

### 8.3 Accessibility & Localization

* **Accessibility:** Support Dynamic Type, VoiceOver labels/hints for icon-only buttons, and sufficient color contrast (WCAG AA).

* **Localization:** All user-facing strings must use `String Catalogs` (`Localizable.xcstrings`). Supported languages: \[e.g., English (en-GB), Spanish (es)\].

## 9. Apple Ecosystem & Native Capabilities

*Check and specify any Apple frameworks or system integrations required.*

* \[ \] **StoreKit 2:** \[e.g., Subscriptions / One-time IAP, Product IDs\]

* \[ \] **Push Notifications (APNs):** \[Local notifications vs. Remote push\]

* \[ \] **Widgets & Live Activities (WidgetKit / ActivityKit):** \[App Group ID required for shared data: `group.com.yourcompany.appname`\]

* \[ \] **Sign in with Apple:** \[Required if offering third-party social login\]

* \[ \] **Hardware / Permissions:** \[e.g., Camera, Photo Library, Location, Face ID, HealthKit\]

  * *Required `Info.plist` Usage Descriptions:* \[List exact strings\]

## 10. Security, Privacy & App Store Compliance

* **Sensitive Data:** Never log tokens, passwords, or PII. Store credentials exclusively in the Keychain.

* **Privacy Manifest (`PrivacyInfo.xcprivacy`):** Document all Required Reason APIs (e.g., `UserDefaults`, file timestamps) and tracking domains.

* **App Transport Security (ATS):** Enforce HTTPS for all network calls.

* **Account Deletion:** \[If accounts exist, specify the in-app account deletion flow required by App Store Review Guidelines.\]

## 11. Error Handling, Logging & Analytics

* **Error Handling:** Define a centralized `AppError` enum conforming to `LocalizedError`. ViewModels catch service errors and map them to user-friendly alert/banner states; never expose raw system/HTTP errors to the user.

* **Logging:** Use Apple's unified logging system (`OSLog` / `Logger`) with subsystem and category tags.

* **Analytics & Crash Reporting:** \[e.g., TelemetryDeck, Crashlytics, or MetricKit — list key events to track.\]

## 12. Testing & Quality Strategy

* **Testing Framework:** \[e.g., Swift Testing (`@Test`, `#expect`) for unit tests; `XCTest` for UI tests\]

* **MVVM Mocking Strategy:** All Services/Repositories must be abstracted behind protocols so ViewModels can be unit-tested in isolation using in-memory mocks (`MockItemService`).

* **Coverage Priorities:**

  1. ViewModel state transitions, validation, and error handling (Unit Tests)

  2. Data persistence & JSON decoding in Services (Unit Tests)

  3. Critical user journeys like onboarding and checkout (UI Tests)

* **CI/CD:** \[e.g., Xcode Cloud or GitHub Actions for automated builds, tests, and TestFlight distribution\]

## 13. Implementation Roadmap (Phased for AI Execution)

*Break the build into small, verifiable milestones so you can feed one phase at a time to your AI coding assistant.*

* **Phase 1: Foundation** – Xcode project setup with the MVVM folder structure, Design System tokens, and core Models.

* **Phase 2: Services & DI** – Protocol-based Services (Networking/Persistence), `AppContainer`, and Mock Services with unit tests.

* **Phase 3: Navigation & Skeleton UI** – Root `TabView`, `Router`, and placeholder Views.

* **Phase 4: Feature Implementation (MVVM)** – Build each Feature's ViewModel + Unit Tests first, then bind to the SwiftUI View.

* **Phase 5: Polish & Ecosystem** – Error states, empty states, accessibility audit, Privacy Manifest, and StoreKit/Widgets.
