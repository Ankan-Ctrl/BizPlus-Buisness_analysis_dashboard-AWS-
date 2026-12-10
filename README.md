# BizPulse — AWS Business Analytics & Operations Dashboard

**BizPulse** is an executive-grade business analytics and operational management web application built with **React 18**, **TypeScript**, **Vite**, and **AWS Amplify Gen 2**. 

It is designed for small-business owners and operators to understand overall business performance, track day-to-day transaction ledgers, monitor inventory replenishment levels, and make data-driven decisions from a unified dashboard.

---

## 🚀 Key Highlights & Capabilities

- **Executive Analytics Overview**:
  - KPI cards: Gross Revenue, Operating Expenses, Net Profit Margin %, and Pending Receivables.
  - Interactive SVG time-series charts for Monthly Revenue vs. Expense trends.
  - Category breakdown donut charts for operating costs.
  - Date filtering: Last 7 Days, Last 30 Days, Last 90 Days, Year-to-Date (YTD), and All Time.
- **Smart Decision Intelligence Engine**:
  - Rule-based alerts identifying low-stock inventory risks, uncollected customer receivables, high customer concentration risks, and cloud cost efficiencies.
  - One-click navigation from insights to the respective ledger.
- **Complete Operational Ledgers**:
  - **Sales & Invoices**: Add, edit, delete transactions with customer association, product lookups, payment status tracking (`COMPLETED`, `PENDING`, `REFUNDED`), and CSV export.
  - **Expense Ledger**: Categorize overhead across Software & Cloud, Payroll, Operations, Marketing, and Inventory, with monthly recurring expense tracking and CSV export.
  - **Customer Directory (CRM)**: Manage enterprise client accounts, tier segmentation (`VIP`, `Active`, `Lead`, `Inactive`), contact info, and lifetime revenue accumulation.
  - **Product & Inventory Catalog**: Track SKUs, selling prices, unit costs, profit margins %, stock counters, and visual replenishment threshold alerts.
- **AWS Amplify Gen 2 Cloud Integration**:
  - Cognito email sign-in, owner-authorized AppSync CRUD operations, and DynamoDB persistence for sales, expenses, customers, and products.
  - Private file storage: signed-in users can upload, list, download, and delete files in their own Amazon S3 storage path.
  - Business records are not stored in browser `localStorage`; the dashboard requires a deployed Amplify backend.
- **AWS Cloud Blueprint & Technical Walkthrough Tab**:
  - Interactive architecture diagram explaining presentation, edge distribution, API orchestration, and persistence layers.
  - Technical talking points for academic, professional, or client presentations.
  - Direct schema and backend code inspector.

---

## ☁️ AWS Cloud Computing Architecture

BizPulse is architected around modern AWS Serverless patterns:

```
[ Browser / Client ] 
        │  (HTTPS / CloudFront Edge CDN)
        ▼
[ AWS Amplify Hosting + Amazon S3 ]
        │  (GraphQL API Query / Mutation)
        ▼
[ AWS AppSync (Managed GraphQL Engine) ] ◄──► [ Amazon Cognito (JWT Auth & User Pool) ]
        │  (Direct IAM Data Resolvers)
        ▼
[ Amazon DynamoDB (NoSQL Data Store) ]
  ├── Sale Table
  ├── Expense Table
  ├── Customer Table
  └── Product Table
```

### Why AWS Amplify Gen 2?
1. **Code-First TypeScript Infrastructure**: No complex CloudFormation JSON/YAML templates. Backend schema is defined in `amplify/data/resource.ts` and type-checked via `tsc`.
2. **End-to-End Type Safety**: Frontend data client inherits TypeScript interfaces directly from backend models.
3. **AppSync GraphQL CRUD**: The dashboard creates, reads, updates, and deletes owner-authorized records through the generated Amplify Data client.
4. **Isolated Sandboxes**: Fast developer cloud environments spun up with `npx ampx sandbox`.

---

## 🛠️ Getting Started (Local Development)

### Prerequisites
- Node.js `>= 20.20.0`
- npm `>= 10.8.0`

### 1. Installation
Clone the repository and install dependencies:
```bash
npm install --legacy-peer-deps
```

### 2. Run Local Development Server
Generate backend outputs first using an AWS account and credentials:
```bash
npx ampx sandbox
```
Keep the sandbox process running while developing; it generates `amplify_outputs.json`.

```bash
npm run dev
```
Open your browser at `http://localhost:5173` and sign in with a Cognito account to access its cloud records. This app no longer uses the old browser demo data, and existing `localStorage` records are not migrated to AWS.

### 3. Build & Type Check
```bash
npm run build
```

### 4. Code Linting
```bash
npm run lint
```

---

## 🌐 Deploying to AWS Cloud

To deploy BizPulse to an AWS backend:

1. **Configure AWS Credentials**:
   ```bash
   aws configure
   ```

2. **Launch Personal AWS Cloud Sandbox**:
   ```bash
   npx ampx sandbox
   ```
   This will synthesize the AWS CDK constructs, deploy AppSync, DynamoDB tables, and Cognito pools to your AWS account, and automatically generate `amplify_outputs.json`.

3. **Deploy with Amplify Hosting**:
   Connect your Git repository to the [AWS Amplify Console](https://console.aws.amazon.com/amplify) for automatic continuous deployment (CI/CD) on every push. Amplify deploys the backend, generates `amplify_outputs.json`, and then builds the React frontend.

### Private file storage

Users sign in through Cognito. Sales, expenses, customers, and products are accessed through the generated Amplify Data client and stored in DynamoDB; model authorization restricts records to their owner. The **File Storage** area uses Amplify Storage backed by Amazon S3, with access restricted to each user's own path. AppSync/Data/S3 calls require a successful backend deployment; the app displays a setup message rather than falling back to browser storage if its Amplify configuration is missing.

Each Cognito user sees only records created under their own account. Existing local demo records are not copied into DynamoDB automatically.

---w
%% Generated by https://gitdiagram.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-
flowchart TD

subgraph group_frontend_shell["Frontend Shell"]
  node_main_entry["Entry and Auth Gate<br/>[main.tsx]"]
  node_app_root["App Root State<br/>[App.tsx]"]
  node_architecture_tab["Architecture Tab"]
end

subgraph group_dashboard_analytics["Dashboard Analytics"]
  node_overview_tab["Executive Overview<br/>[OverviewTab.tsx]"]
  node_metric_card["KPI Metric Cards<br/>[MetricCard.tsx]"]
  node_decision_assistant["Decision Assistant"]
  node_revenue_expense_chart["Revenue Expense Chart"]
  node_category_donut_chart["Category Donut Chart"]
end

subgraph group_operations_ledgers["Operational Ledgers"]
  node_sales_tab["Sales Ledger<br/>[SalesTab.tsx]"]
  node_expenses_tab["Expense Ledger<br/>[ExpensesTab.tsx]"]
  node_customers_tab["Customer Directory<br/>[CustomersTab.tsx]"]
  node_inventory_tab["Inventory Catalog<br/>[InventoryTab.tsx]"]
  node_files_tab["Private Files<br/>[FilesTab.tsx]"]
end

subgraph group_forms_modals["Record Forms"]
  node_sale_modal["Sale Form<br/>[SaleModal.tsx]"]
  node_expense_modal["Expense Form<br/>[ExpenseModal.tsx]"]
  node_customer_modal["Customer Form<br/>[CustomerModal.tsx]"]
  node_product_modal["Product Form<br/>[ProductModal.tsx]"]
end

subgraph group_data_services["Data Services"]
  node_business_data_wrapper["Data Service Wrapper"]
  node_business_data_client["Amplify Data Client"]
  node_analytics_service["Analytics Service"]
  node_csv_export["CSV Export"]
end

subgraph group_aws_backend["AWS Backend"]
  node_amplify_backend["Amplify Backend<br/>[backend.ts]"]
  node_cognito_auth["Cognito Auth<br/>[resource.ts]"]
  node_appsync_schema["AppSync Data Schema<br/>[resource.ts]"]
  node_dynamodb[("DynamoDB Tables<br/>[resource.ts]")]
  node_s3_storage[("S3 Private Storage<br/>[resource.ts]")]
end

node_operator(("Business Owner"))

node_operator -->|"signs in via"| node_main_entry
node_main_entry -->|"renders"| node_app_root
node_main_entry -->|"requires sign-in"| node_cognito_auth
node_app_root -->|"renders"| node_overview_tab
node_app_root -->|"renders"| node_sales_tab
node_app_root -->|"renders"| node_expenses_tab
node_app_root -->|"renders"| node_customers_tab
node_app_root -->|"renders"| node_inventory_tab
node_app_root -->|"renders lazily"| node_files_tab
node_app_root -->|"renders"| node_architecture_tab
node_app_root -->|"opens"| node_sale_modal
node_app_root -->|"opens"| node_expense_modal
node_app_root -->|"opens"| node_customer_modal
node_app_root -->|"opens"| node_product_modal
node_app_root -->|"calls"| node_business_data_wrapper
node_app_root -->|"computes with"| node_analytics_service
node_app_root -->|"exports via"| node_csv_export
node_business_data_wrapper -->|"delegates to"| node_business_data_client
node_business_data_client -->|"GraphQL CRUD via"| node_appsync_schema
node_appsync_schema -->|"persists to"| node_dynamodb
node_files_tab -->|"uploads/downloads via"| node_s3_storage
node_files_tab -->|"gets session from"| node_cognito_auth
node_overview_tab -->|"renders"| node_metric_card
node_overview_tab -->|"renders"| node_revenue_expense_chart
node_overview_tab -->|"renders"| node_category_donut_chart
node_overview_tab -->|"renders"| node_decision_assistant
node_amplify_backend -->|"composes"| node_cognito_auth
node_amplify_backend -->|"composes"| node_appsync_schema
node_amplify_backend -->|"composes"| node_s3_storage
node_cognito_auth -.->|"authorizes"| node_appsync_schema

click node_main_entry "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/src/main.tsx"
click node_app_root "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/src/App.tsx"
click node_architecture_tab "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/src/components/Architecture/ArchitectureTab.tsx"
click node_overview_tab "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/src/components/Dashboard/OverviewTab.tsx"
click node_metric_card "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/src/components/Dashboard/MetricCard.tsx"
click node_decision_assistant "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/src/components/Dashboard/DecisionAssistant.tsx"
click node_revenue_expense_chart "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/src/components/Charts/RevenueExpenseChart.tsx"
click node_category_donut_chart "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/src/components/Charts/CategoryDonutChart.tsx"
click node_sales_tab "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/src/components/Sales/SalesTab.tsx"
click node_expenses_tab "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/src/components/Expenses/ExpensesTab.tsx"
click node_customers_tab "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/src/components/Customers/CustomersTab.tsx"
click node_inventory_tab "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/src/components/Inventory/InventoryTab.tsx"
click node_files_tab "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/src/components/Storage/FilesTab.tsx"
click node_sale_modal "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/src/components/Modals/SaleModal.tsx"
click node_expense_modal "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/src/components/Modals/ExpenseModal.tsx"
click node_customer_modal "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/src/components/Modals/CustomerModal.tsx"
click node_product_modal "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/src/components/Modals/ProductModal.tsx"
click node_business_data_wrapper "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/src/services/businessDataService.ts"
click node_business_data_client "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/src/services/businessDataClient.ts"
click node_analytics_service "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/src/services/analyticsService.ts"
click node_csv_export "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/src/services/csvExportService.ts"
click node_amplify_backend "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/amplify/backend.ts"
click node_cognito_auth "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/amplify/auth/resource.ts"
click node_appsync_schema "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/amplify/data/resource.ts"
click node_dynamodb "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/amplify/data/resource.ts"
click node_s3_storage "https://github.com/ankan-ctrl/bizplus-buisness_analysis_dashboard-aws-/blob/main/amplify/storage/resource.ts"

classDef toneNeutral fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#0f172a
classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
classDef toneRose fill:#ffe4e6,stroke:#e11d48,stroke-width:1.5px,color:#881337
classDef toneIndigo fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81
classDef toneTeal fill:#ccfbf1,stroke:#0f766e,stroke-width:1.5px,color:#134e4a
class node_main_entry,node_app_root,node_architecture_tab toneBlue
class node_overview_tab,node_metric_card,node_decision_assistant,node_revenue_expense_chart,node_category_donut_chart toneAmber
class node_sales_tab,node_expenses_tab,node_customers_tab,node_inventory_tab,node_files_tab toneMint
class node_sale_modal,node_expense_modal,node_customer_modal,node_product_modal toneRose
class node_business_data_wrapper,node_business_data_client,node_analytics_service,node_csv_export,node_operator toneIndigo
class node_amplify_backend,node_cognito_auth,node_appsync_schema,node_dynamodb,node_s3_storage toneTeal

## 📂 Project Structure

```
amplify-vite-react-template/
├── amplify/                       # AWS Amplify Gen 2 Backend Definitions
│   ├── auth/                      # Amazon Cognito User Pool authentication configuration
│   │   └── resource.ts
│   ├── data/                      # AppSync GraphQL schema & DynamoDB models (Sale, Expense, Customer, Product)
│   │   └── resource.ts
│   ├── storage/                   # Private, per-user Amazon S3 file storage
│   │   └── resource.ts
│   └── backend.ts                 # Main CDK backend definition
├── src/
│   ├── components/
│   │   ├── Architecture/          # AWS Cloud Architecture presentation tab & code inspector
│   │   ├── Charts/                # Interactive SVG time series & category donut charts
│   │   ├── Common/                # Header, Sidebar navigation, Toast container
│   │   ├── Customers/             # Customer CRM directory & account tiers
│   │   ├── Dashboard/             # Executive Overview, MetricCards, Decision Assistant
│   │   ├── Expenses/              # Operating expense ledger & categories
│   │   ├── Inventory/             # Product catalog & stock replenishment alerts
│   │   ├── Modals/                # Modals for creating/editing Sales, Expenses, Customers, Products
│   │   ├── Sales/                 # Revenue transactions ledger & status filters
│   │   └── Storage/               # Authenticated Amazon S3 file manager
│   ├── data/                      # Legacy illustrative sample dataset (not loaded by the app)
│   ├── services/                  # Analytics, Amplify Data, and CSV export services
│   ├── types/                     # Central TypeScript interfaces
│   ├── App.css                    # Modern dark SaaS design system
│   ├── App.tsx                    # Root application component
│   └── main.tsx                   # Entry point with graceful Amplify configuration
├── package.json
└── README.md
```

---

## 📄 License
This project is open-source under the MIT-0 License.
