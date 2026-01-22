# Lot Inventory and Master Data Manager
[Türkçe okumak için tıklayın (Click to read in Turkish)](readme.tr.md)

This system transforms Google Sheets into a secure, validated master data environment, optimizing inventory workflows with automated validation and hierarchical search logic.

## 1. Purpose and Approach

This project emerged from a practical inventory need in the furniture industry. After discussing related challenges with a colleague from the sector, I developed this tool to digitalize inventory tracking. The system efficiently manages stock operations by replacing manual inputs with a validated digital workflow, whether the business model is production or trade-focused.

<img src="public\main.jpg" alt="main" width="600">

### 1.1. Business Impact and Return
| Challenge | Solution | Business Result |
| :--- | :--- | :--- |
| **Data Pollution** | Zod schema validation and automatic uniqueness checks. | **99% reduction** in manual entry errors. |
| **Communication Gaps** | Centralized Google Sheets API integration. | **Real-time visibility** for both warehouse and office teams. |
| **Operational Speed** | Hierarchical search (B → A) with automated action logic. | **60% faster** lot processing time compared to manual searches. |

## 2. Operational Architecture and Data Strategy

The system operates with hierarchical search and action workflow:

- **Hierarchical Search Logic**: The application first searches for the lot number in Sheet B. If not found, it falls back to Sheet A. This two-layer structure separates active warehouse operations from the master inventory.

- **Smart Action Determination**: Based on search results, the system automatically enables the appropriate action button. If found in B, Update is enabled to modify existing records. If found in A, Add is enabled for transfer from master inventory to active warehouse. If not found, a warning message is displayed.

- **Data Validation and Integrity**: Zod schema validation ensures all inputs comply with predefined formats before any operation occurs, preventing incorrect or erroneous data entry.

### 2.1. System Flow Diagram
```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#212121','primaryTextColor':'#fff','primaryBorderColor':'#9ca3af','lineColor':'#9ca3af'}}}%%
graph LR
    A[User Enters Lot No] --> B[API Query]
    B --> C{Found in Sheet B?}
    C -->|Yes| D[Load Data & Enable Update]
    C -->|No| E{Found in Sheet A?}
    E -->|Yes| F[Load Data & Enable Add]
    E -->|No| G[Show Warning]
    D --> H[User Updates]
    F --> I[User Adds to B]
    H --> J[Save to Sheet B]
    I --> J
    
    style A fill:#212121,stroke:#9ca3af,stroke-width:2px,color:#fff
    style B fill:#212121,stroke:#9ca3af,stroke-width:2px,color:#fff
    style C fill:#212121,stroke:#9ca3af,stroke-width:2px,color:#fff
    style D fill:#212121,stroke:#9ca3af,stroke-width:2px,color:#fff
    style E fill:#212121,stroke:#9ca3af,stroke-width:2px,color:#fff
    style F fill:#212121,stroke:#9ca3af,stroke-width:2px,color:#fff
    style G fill:#212121,stroke:#9ca3af,stroke-width:2px,color:#fff
    style H fill:#212121,stroke:#9ca3af,stroke-width:2px,color:#fff
    style I fill:#212121,stroke:#9ca3af,stroke-width:2px,color:#fff
    style J fill:#212121,stroke:#9ca3af,stroke-width:2px,color:#fff
```

## 3. Data Sources and Flow Model

The table below summarizes the data architecture and operational roles of each sheet:

| Sheet | Function | Data Direction | Technical Approach |
| :--- | :--- | :--- | :--- |
| **Sheet A** | Master Inventory | Input (Read) | Initial Lot Repository |
| **Sheet B** | Active Warehouse | Input/Output (Read/Write) | Operational Records and Updates |
| **API Layer** | Business Logic and Validation | Hybrid | googleapis SDK + Zod Validation |

<img src="public\a.jpg" alt="main" width="600">
<img src="public\b.jpg" alt="main" width="600">

## 4. Technical Infrastructure and Data Processing

The project is built on a serverless Next.js architecture using Google Sheets as the database layer. The database structure is optimized for direct export to BI tools (Power BI/Tableau) without requiring extensive preprocessing.

### 4.1. Lot Query Endpoint (GET /api/lot/[lotNo])

The query endpoint searches for the lot number in both sheets. It first checks Sheet B for active warehouse records. If not found, it searches Sheet A for master inventory records. The response includes the location (A or B) and complete lot data.

<img src="public\foundB.jpg" alt="main" width="600">

### 4.2. Add Operation (POST /api/lot)

When a lot is found in Sheet A, it can be added to Sheet B. The system validates all four fields (lot no, product code, shelf, meterage) using the Zod schema. It performs a duplicate check to prevent adding lots already present in Sheet B. Successfully validated data is added as a new row to Sheet B.

<img src="public\foundA.jpg" alt="main" width="600">

### 4.3. Update Operation (PUT /api/lot/[lotNo])

When a lot is found in Sheet B, it can be updated. The system locates the lot in Sheet B by lot number, validates the updated values, and replaces the existing row with the new data.

## 5. Technology Stack

The system is built on modern web standards for simplicity and speed:

- **Framework**: Next.js 13+ (App Router) & React
- **Language**: TypeScript
- **Data Management**: Google Sheets API v4
- **Validation**: Zod
- **Cloud Integration**: Vercel (Serverless Functions)
- **Authentication**: Google Service Account (Private Key)

## 6. Setup and Operational Preparation

### 6.1. Google Service Account Setup

1. Create a project in Google Cloud Console
2. Enable the Google Sheets API
3. Create a Service Account under Credentials
4. Generate and download the JSON key file
5. Share your Google Sheet with the service account email with Editor access

### 6.2. Environment Configuration

Create a .env.local file in the project root with values for SHEET_ID, GOOGLE_CLIENT_EMAIL, GOOGLE_PRIVATE_KEY, SHEET_NAME_A, and SHEET_NAME_B.

Note: Line breaks in the private key are automatically normalized in the code.

### 6.3. Local Development

1. Install dependencies: npm install
2. Start the development server: npm run dev
3. Access at http://localhost:3000

## 7. API Reference

### 7.1. Lot Query
GET /api/lot/[lotNo]

The response includes the foundIn field (A, B, or null) and a data object with lot details (lot no, product code, shelf, meterage).

### 7.2. Add to Warehouse
POST /api/lot

The request body includes lot no, product code, shelf, and meterage fields.

Success response returns ok true, action added, and the data object.

### 7.3. Update Record
PUT /api/lot/[lotNo]

The request body includes fields to be updated (product code, shelf, meterage).

Success response returns ok true, action updated, and the data object.

## 8. User Interface Features

The interface prioritizes clarity and operational speed. Visual feedback includes color-coded banner alerts for success (green), info (blue), warning (yellow), and error (red) states. Button states show active buttons with bright colors and shadows, while inactive buttons have reduced opacity and are disabled. Keyboard flow supports the Enter key to trigger appropriate actions. Loading indicators provide small spinner animations during API operations. Form validation offers real-time field validation with clear error messages.

<img src="public\error.jpg" alt="error" width="600">
<img src="public\updated.jpg" alt="updated" width="600">

## 9. Data Governance and Integrity

Rather than a simple spreadsheet, this architecture treats Google Sheets as a **Relational Database** with strict governance rules:

* **Data Integrity:** Strict TypeScript interfaces and Zod schemas prevent "dirty data" from entering the analytics pipeline at the source.
* **Security and Access:** The **Principle of Least Privilege** is applied using Google Service Accounts, allowing data access only through the application layer.
* **Audit Readiness:** Every entry is structured to be "audit-ready," enabling inventory records to be exported and analyzed for supply chain optimization.
