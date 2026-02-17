```mermaid
flowchart TD
    START1[Human Request] --> TRIGGER[Trigger]
    START2[Time Trigger/<br/>Scheduler] --> TRIGGER
    
    TRIGGER --> B[Azure Function<br/>Movius Archiver]
    
    A[Movius Platform] --> A1[Call Records <br/> SMS Records <br/> Images <br/> Audio Recordings]
    
    B --> B1[Read Credentials from<br/>Azure Key Vault]
    B1 --> B2[Call Movius APIs]
    B2 --> B3[Extract Call/Message Data]
    
    A1 --> B2
    
    B3 --> C[Data Conversion in Connector]
    
    C --> C1[CSV Files<br/>Call/Message Metadata]
    C --> C2[Image Files]
    C --> C3[Audio Files]
    
    C1 --> D1[Azure Blob Storage<br/>moviuslist container]
    C2 --> D2[Azure Blob Storage<br/>moviusimages container]
    C3 --> D3[Azure Blob Storage<br/>moviusaudio container]
    
    D1 --> E[Microsoft Purview<br/>Governance Mode]
    D2 --> E
    D3 --> E
    
    E --> E1[Discover Files]
    E1 --> E2[Catalog Files]
    E2 --> E3[Apply Classifications &<br/>Governance Policies]
    
    style START1 fill:#ffeb3b
    style START2 fill:#ffeb3b
    style TRIGGER fill:#ff9800
    style A fill:#e1f5fe
    style B fill:#f3e5f5
    style C fill:#fff3e0
    style D1 fill:#e8f5e8
    style D2 fill:#e8f5e8
    style D3 fill:#e8f5e8
    style E fill:#fce4ec
```