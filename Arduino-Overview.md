```mermaid
flowchart TD
    A[loop] --> B{canClickBtn?}

    B -->|Yes| C[ButtonClick]
    B -->|No| D

    C --> D

    D{Not canClickBtn AND Not configMode AND Not connectFail OR isSaved?}

    D -->|No| E
    D -->|Yes| F{WiFi Connected?}

    F -->|No| G[WiFiConnect]
    F -->|Yes| H

    G --> H

    H{EPD refresh timer expired?}

    H -->|Yes| I[updateDisplay]
    H -->|No| E

    I --> E

    E{configMode?}

    E -->|Yes| J[APConnect]
    E -->|No| K[End Loop]

    J --> L{isSaved?}

    L -->|No| M[updateLED]
    L -->|Yes| K

    M --> K
```

```mermaid
flowchart TD
    A[ButtonClick] --> B[Read button state]

    B --> C{Released? LOW -> HIGH}

    C -->|Yes| D[Enable config mode]
    D --> E[isSaved = false]
    E --> F[Disconnect WiFi]

    C -->|No| G

    F --> G

    G{State changed OR previous HIGH?}

    G -->|Yes| H[canClickBtn = false]
    G -->|No| I[Return]
```

```mermaid
flowchart TD
    A[Power On] --> B[Wait for Button]

    B --> C{Button Pressed?}

    C -->|Yes| D[Start Access Point]
    D --> E[User enters WiFi credentials]
    E --> F[Save credentials to EEPROM]

    F --> G[Connect to WiFi]

    C -->|No| G

    G --> H{Connected?}

    H -->|No| I[LED Error State]
    H -->|Yes| L[updateDisplay]
```

```mermaid
flowchart TD
    A[updateDisplay] --> B[Fetch JSON]
    B --> C{Fetch Successful?}

    C -->|No| D[Log Error]
    D --> E[Return]

    C -->|Yes| F[Parse JSON]

    F --> H[Convert JSON to Draw Commands]

    H --> I[Execute Draw Commands]

    I --> J[Set Refresh Timer]

    J --> K[Return]
```