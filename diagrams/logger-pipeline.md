# Logger Pipeline Diagram

```mermaid
flowchart TD
    A["Audio file selected"] --> B["Capture event metadata"]
    B --> C["Queue in RAM"]
    C --> D["Background writer"]
    D --> E["Take CSV"]
    E --> F["PC export / timeline preparation"]
```

This diagram is conceptual. It does not disclose firmware hooks or implementation details.

