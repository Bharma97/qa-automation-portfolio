
# Selenium Java TestNG – Framework Architecture

## Overview

The framework follows a Hybrid Automation Framework architecture combining Page Object Model (POM), reusable utilities, data-driven testing, and centralised test execution.

## Architecture Diagram

```mermaid
flowchart TB

    subgraph EXEC["1. TEST EXECUTION LAYER"]
        A["TestNG Suite<br/>testng.xml"]
        B["Test Classes<br/>LoginTest / ProductTest / CartTest"]
        A --> B
    end

    subgraph TEST["2. TEST ORCHESTRATION LAYER"]
        C["BaseTest"]
        D["TestNG Annotations<br/>BeforeMethod / AfterMethod"]
        E["Assertions<br/>TestNG Assert"]
        B --> C
        C --> D
        B --> E
    end

    subgraph PAGE["3. PAGE OBJECT LAYER"]
        F["LoginPage"]
        G["InventoryPage"]
        H["CartPage"]
        I["Page Locators & Actions"]
        D --> F
        D --> G
        D --> H
        F --> I
        G --> I
        H --> I
    end

    subgraph CORE["4. CORE FRAMEWORK LAYER"]
        J["DriverFactory"]
        K["WebDriver Management"]
        L["Wait Utilities"]
        M["Configuration Manager"]
        N["Screenshot Utility"]
        C --> J
        J --> K
        I --> L
        M --> J
        B --> N
    end

    subgraph DATA["5. TEST DATA LAYER"]
        O["JSON / Excel Test Data"]
        P["Properties Configuration"]
        Q["Test Data Provider"]
        O --> Q
        Q --> B
        P --> M
    end

    subgraph BROWSER["6. BROWSER INTERACTION"]
        R["Selenium WebDriver"]
        S["Chrome / Firefox / Edge"]
        T["Web Application"]
        K --> R
        L --> R
        R --> S
        S --> T
    end

    subgraph REPORT["7. REPORTING & DELIVERY"]
        U["TestNG Results"]
        V["Extent / Allure Reports"]
        W["Execution Logs"]
        X["GitHub Actions / Jenkins"]
        B --> U
        N --> V
        U --> V
        B --> W
        X --> A
    end

    style EXEC fill:#172554,color:#fff,stroke:#3b82f6
    style TEST fill:#1e3a8a,color:#fff,stroke:#60a5fa
    style PAGE fill:#164e63,color:#fff,stroke:#22d3ee
    style CORE fill:#14532d,color:#fff,stroke:#4ade80
    style DATA fill:#713f12,color:#fff,stroke:#fbbf24
    style BROWSER fill:#581c87,color:#fff,stroke:#c084fc
    style REPORT fill:#7f1d1d,color:#fff,stroke:#f87171
```

## Architecture Components

| Layer | Responsibility |
|---|---|
| Test Execution | TestNG suite and test classes |
| Test Orchestration | Test lifecycle and assertions |
| Page Object | Page locators and reusable actions |
| Core Framework | Driver management and utilities |
| Test Data | JSON, Excel and configuration |
| Browser Interaction | Selenium and browser execution |
| Reporting & Delivery | Test results, logs and CI/CD |

## Design Principles

- Separation of test logic and page interactions.
- Reusable WebDriver management.
- Centralised configuration.
- Data-driven test execution.
- Maintainable and scalable framework design.
- Automated reporting and CI/CD integration.

## Technology Stack

Java | Selenium WebDriver | TestNG | Maven | Page Object Model | GitHub Actions

---