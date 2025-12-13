```mermaid
flowchart TD
    A[Start] --> B[Podaj URL]
    B --> C[Walidacja adresu]
    C --> D[Moduł analizy]
    D --> E[Sprawdź HTTPS]
    D --> F[Test XSS]
    D --> G[Test SQL Injection]
    E --> H[Generuj raport]
    F --> H
    G --> H
    H --> I[Zapis wyników]
    I --> J[Koniec]
```
