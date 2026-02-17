```mermaid
flowchart TD
    START1[Human Request] --> TRIGGER[Trigger]
    START2[Time Trigger/<br/>Scheduler] --> TRIGGER
    
    TRIGGER --> B[Enhanced Azure Function<br/>Movius Archiver + eDiscovery]
    
    A[Movius Platform] --> A1[Call Records <br/> SMS Records <br/> Images <br/> Audio Recordings]
    
    B --> B1[Read Credentials from<br/>Azure Key Vault]
    B1 --> B2[Call Movius APIs<br/>+ Graph API Permissions]
    B2 --> B3[Extract Call/Message Data]
    
    A1 --> B2
    
    B3 --> C[Enhanced Data Conversion]
    
    C --> C1[Enriched CSV Files<br/>eDiscovery Metadata]
    C --> C2[Image Files<br/>with Searchable Properties]
    C --> C3[Audio Files<br/>with Metadata Tags]
    
    C1 --> D1[Azure Blob Storage<br/>Backup/Raw Data]
    C2 --> D2[Azure Blob Storage<br/>Backup/Raw Data]
    C3 --> D3[Azure Blob Storage<br/>Backup/Raw Data]
    
    C1 --> SP1[SharePoint Online<br/>call-records folder]
    C2 --> SP2[SharePoint Online<br/>images folder]
    C3 --> SP3[SharePoint Online<br/>audio folder]
    
    SP1 --> E[Microsoft Purview<br/>Enhanced Governance + eDiscovery]
    SP2 --> E
    SP3 --> E
    D1 --> E
    D2 --> E
    D3 --> E
    
    E --> E1[Auto-Discover & Index<br/>SharePoint Content]
    E1 --> E2[Apply Data Classifications<br/>& Governance Policies]
    E2 --> E3[eDiscovery Ready<br/>Searchable Content]
    
    E3 --> F[Microsoft Purview<br/>eDiscovery Portal]
    F --> F1[Create Cases]
    F --> F2[Content Search<br/>KeyQL Queries]
    F --> F3[Legal Hold]
    F --> F4[Export Results]
    
    F2 --> G[Search Results]
    G --> G1[Participant Communications]
    G --> G2[Date Range Queries]
    G --> G3[Content Keyword Search]
    G --> G4[Media File Discovery]
    
    style START1 fill:#ffeb3b
    style START2 fill:#ffeb3b
    style TRIGGER fill:#ff9800
    style A fill:#e1f5fe
    style B fill:#f3e5f5
    style C fill:#fff3e0
    style D1 fill:#e8f5e8
    style D2 fill:#e8f5e8
    style D3 fill:#e8f5e8
    style SP1 fill:#e3f2fd
    style SP2 fill:#e3f2fd
    style SP3 fill:#e3f2fd
    style E fill:#fce4ec
    style F fill:#f1f8e9
    style G fill:#fff8e1
```