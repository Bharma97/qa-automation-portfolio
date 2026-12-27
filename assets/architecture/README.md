# Architecture Diagrams

Store portfolio diagrams here. The following Mermaid diagram is a starter example for the Selenium Java TestNG framework.

```mermaid
flowchart TD
    A[TestNG Test Class] --> B[Page Object]
    B --> C[Selenium WebDriver]
    C --> D[Browser]
    A --> E[Assertions]
    F[Base Test] --> C
    G[Configuration] --> F
    H[Test Data] --> A
    A --> I[Test Results and Reports]
```

Update the diagram when the actual implementation changes. Do not show components as implemented until they exist in the code.
