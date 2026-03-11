# Pharmacy Management System

## Overview
A full-stack pharmacy management system with AI-powered demand forecasting, inventory management, customer relationship management, and intelligent billing with GST support.

## Features
- Authentication & Authorization (Admin, Pharmacist, Cashier)
- Real-time Dashboard with sales trends and revenue charts
- Stock Management with low stock alerts
- Customer Management with purchase history
- Billing System with GST calculations and print support
- AI-powered Demand Predictions
- AI ChatBot for pharmacy queries
- Dark/Light theme support
- Responsive design

## Tech Stack
- **Frontend:** React 18.2, Vite 5.0, Tailwind CSS 3.3, Recharts
- **Backend:** FastAPI 0.104, MongoDB 7.0, Motor, Pydantic
- **ML:** Scikit-learn, Pandas, NumPy
- **DevOps:** Docker & Docker Compose

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        Docker Compose                           │
│                                                                 │
│  ┌──────────────┐    ┌──────────────────┐    ┌──────────────┐   │
│  │   Frontend    │    │     Backend      │    │   MongoDB    │   │
│  │   (React)     │───▶│    (FastAPI)     │───▶│   Database   │   │
│  │  Port: 5173   │    │   Port: 8000    │    │  Port: 27017 │   │
│  └──────────────┘    └──────────────────┘    └──────────────┘   │
│         │                    │                       │           │
│         │                    ▼                       │           │
│         │            ┌──────────────┐                │           │
│         │            │  ML Service  │                │           │
│         │            │ (Scikit-learn)│                │           │
│         │            └──────────────┘                │           │
│         │                                            │           │
│         ▼                                            ▼           │
│  ┌──────────────┐                          ┌──────────────────┐  │
│  │  Tailwind CSS │                          │  Collections:    │  │
│  │  Recharts     │                          │  - users         │  │
│  │  Lucide Icons │                          │  - medicines     │  │
│  └──────────────┘                          │  - sales         │  │
│                                            │  - customers     │  │
│                                            │  - suppliers     │  │
│                                            │  - purchase_orders│  │
│                                            └──────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### Request Flow / Workflow

#### General Request Flow
```
┌────────┐       ┌───────────┐       ┌─────────┐       ┌─────────┐
│ Browser │──────▶│  React    │──────▶│ FastAPI  │──────▶│ MongoDB │
│         │◀──────│  (Vite)   │◀──────│ Backend  │◀──────│         │
└────────┘       └───────────┘       └─────────┘       └─────────┘
   User            Frontend            Backend           Database
                                         │
                                         ▼
                                   ┌───────────┐
                                   │ ML Model  │
                                   │(Predictions│
                                   │ & ChatBot) │
                                   └───────────┘
```

#### Authentication Workflow
```
┌──────┐    ┌──────────┐    ┌──────────┐    ┌─────────┐
│ User │    │ Auth.jsx  │    │ auth.py  │    │ MongoDB │
└──┬───┘    └────┬─────┘    └────┬─────┘    └────┬────┘
   │  Login/     │               │               │
   │  Signup     │               │               │
   │────────────▶│  POST /login  │               │
   │             │──────────────▶│ Verify creds  │
   │             │               │──────────────▶│
   │             │               │◀──────────────│
   │             │  JWT Token    │               │
   │             │◀──────────────│               │
   │  Dashboard  │               │               │
   │◀────────────│               │               │
   │             │               │               │
   │  (All next requests include JWT in header)  │
```

#### Sales & Billing Workflow
```
┌──────┐    ┌──────────┐    ┌───────────┐    ┌──────────┐    ┌─────────┐
│ User │    │Sales.jsx /│    │ sales.py /│    │medicines │    │ MongoDB │
│      │    │Billing.jsx│    │billing.py │    │   .py    │    │         │
└──┬───┘    └────┬─────┘    └─────┬─────┘    └────┬─────┘    └────┬────┘
   │ Create      │                │               │               │
   │ Sale        │                │               │               │
   │────────────▶│ POST /sales    │               │               │
   │             │───────────────▶│ Validate items│               │
   │             │                │──────────────▶│ Check stock   │
   │             │                │               │──────────────▶│
   │             │                │               │◀──────────────│
   │             │                │ Deduct stock  │               │
   │             │                │──────────────▶│ Update qty    │
   │             │                │               │──────────────▶│
   │             │                │ Save sale     │               │
   │             │                │──────────────────────────────▶│
   │             │                │◀──────────────────────────────│
   │             │  Invoice +     │               │               │
   │             │  GST details   │               │               │
   │             │◀───────────────│               │               │
   │ Print/View  │                │               │               │
   │◀────────────│                │               │               │
```

#### Inventory & Stock Workflow
```
┌──────┐    ┌───────────┐    ┌──────────┐    ┌─────────┐
│ User │    │Inventory/ │    │medicines │    │ MongoDB │
│      │    │Stock.jsx  │    │   .py    │    │         │
└──┬───┘    └────┬──────┘    └────┬─────┘    └────┬────┘
   │ View Stock  │                │               │
   │────────────▶│ GET /medicines │               │
   │             │───────────────▶│  Query all    │
   │             │                │──────────────▶│
   │             │                │◀──────────────│
   │             │  Medicine list │               │
   │             │◀───────────────│               │
   │◀────────────│                │               │
   │             │                │               │
   │ Add/Edit    │                │               │
   │ Medicine    │ POST/PUT       │               │
   │────────────▶│───────────────▶│  Validate     │
   │             │                │──────────────▶│
   │             │                │◀──────────────│
   │             │  Confirmation  │               │
   │             │◀───────────────│               │
   │◀────────────│                │               │
   │             │                │               │
   │     ┌───────────────────────────────────┐    │
   │     │ Low Stock Alert (auto-triggered)  │    │
   │     │ notifications.py checks quantity  │    │
   │     │ < threshold → NotificationCenter  │    │
   │     └───────────────────────────────────┘    │
```

#### Purchase Order Workflow
```
┌──────┐    ┌────────────┐    ┌────────────┐    ┌──────────┐    ┌─────────┐
│ User │    │PurchaseOrders│   │purchase_   │    │suppliers │    │ MongoDB │
│      │    │   .jsx     │    │orders.py   │    │   .py    │    │         │
└──┬───┘    └─────┬──────┘    └─────┬──────┘    └────┬─────┘    └────┬────┘
   │ Create PO    │                 │                │               │
   │─────────────▶│ POST /po        │                │               │
   │              │────────────────▶│ Get supplier   │               │
   │              │                 │───────────────▶│ Lookup        │
   │              │                 │                │──────────────▶│
   │              │                 │                │◀──────────────│
   │              │                 │ Save PO        │               │
   │              │                 │  (status:      │               │
   │              │                 │   pending)     │               │
   │              │                 │──────────────────────────────▶│
   │              │                 │◀──────────────────────────────│
   │              │  PO Created     │                │               │
   │              │◀────────────────│                │               │
   │◀─────────────│                 │                │               │
   │              │                 │                │               │
   │ Approve/     │ PUT /po/:id     │                │               │
   │ Receive PO   │────────────────▶│ Update status  │               │
   │─────────────▶│                 │ (approved →    │               │
   │              │                 │  received)     │               │
   │              │                 │──────────────────────────────▶│
   │              │                 │ Update stock   │               │
   │              │                 │──────────────────────────────▶│
   │              │  Confirmation   │                │               │
   │              │◀────────────────│                │               │
   │◀─────────────│                 │                │               │
```

#### AI Prediction & ChatBot Workflow
```
┌──────┐    ┌────────────┐    ┌────────────┐    ┌──────────┐    ┌─────────┐
│ User │    │Predictions/│    │predictions │    │ ML Model │    │ MongoDB │
│      │    │ChatBot.jsx │    │   .py      │    │(ml_model │    │         │
│      │    │            │    │            │    │  .py)    │    │         │
└──┬───┘    └─────┬──────┘    └─────┬──────┘    └────┬─────┘    └────┬────┘
   │ Request      │                 │                │               │
   │ Forecast     │                 │                │               │
   │─────────────▶│ GET /predictions│                │               │
   │              │────────────────▶│ Fetch history  │               │
   │              │                 │──────────────────────────────▶│
   │              │                 │◀──────────────────────────────│
   │              │                 │ Run ML model   │               │
   │              │                 │───────────────▶│               │
   │              │                 │  Scikit-learn  │               │
   │              │                 │  trains on     │               │
   │              │                 │  sales data    │               │
   │              │                 │◀───────────────│               │
   │              │  Forecasted     │                │               │
   │              │  demand data    │                │               │
   │              │◀────────────────│                │               │
   │ Charts &     │                 │                │               │
   │ Insights     │                 │                │               │
   │◀─────────────│                 │                │               │
```

#### Summary of Route Handlers
| Route File           | Endpoint Prefix    | Responsibility                          |
|----------------------|--------------------|-----------------------------------------|
| `auth.py`            | `/api/auth`        | Login, Signup, Token validation          |
| `medicines.py`       | `/api/medicines`   | CRUD operations on medicine inventory    |
| `sales.py`           | `/api/sales`       | Record and query sales transactions      |
| `billing.py`         | `/api/billing`     | Generate invoices with GST calculations  |
| `customers.py`       | `/api/customers`   | Manage customer profiles and history     |
| `suppliers.py`       | `/api/suppliers`   | Supplier management                      |
| `purchase_orders.py` | `/api/purchase-orders` | Purchase order lifecycle             |
| `predictions.py`     | `/api/predictions` | ML-based demand forecasting              |
| `reports.py`         | `/api/reports`     | Analytics and report generation          |
| `notifications.py`   | `/api/notifications` | Alerts for low stock, expiry, etc.     |

## Project Structure

```
pharmacy-management-system/
├── docker-compose.yml           # Container orchestration
├── backend/
│   ├── Dockerfile               # Backend container config
│   ├── requirements.txt         # Python dependencies
│   ├── seed_data.py             # Database seeding script
│   ├── migrate_po_statuses.py   # PO status migration utility
│   └── app/
│       ├── __init__.py
│       ├── main.py              # FastAPI app entry point
│       ├── database.py          # MongoDB connection setup
│       ├── models.py            # Pydantic data models
│       ├── routes/
│       │   ├── auth.py          # Authentication endpoints
│       │   ├── medicines.py     # Medicine CRUD endpoints
│       │   ├── sales.py         # Sales endpoints
│       │   ├── billing.py       # Billing & invoice endpoints
│       │   ├── customers.py     # Customer management
│       │   ├── suppliers.py     # Supplier management
│       │   ├── purchase_orders.py # Purchase order endpoints
│       │   ├── predictions.py   # ML prediction endpoints
│       │   ├── reports.py       # Reporting endpoints
│       │   └── notifications.py # Notification endpoints
│       └── services/
│           └── ml_model.py      # ML model for demand forecasting
├── frontend/
│   ├── Dockerfile               # Frontend container config
│   ├── package.json             # Node.js dependencies
│   ├── vite.config.js           # Vite build configuration
│   ├── tailwind.config.js       # Tailwind CSS configuration
│   ├── index.html               # HTML entry point
│   └── src/
│       ├── main.jsx             # React entry point
│       ├── App.jsx              # Root component with routing
│       ├── index.css            # Global styles
│       ├── components/
│       │   ├── Auth.jsx         # Login/Signup forms
│       │   ├── Dashboard.jsx    # Main dashboard view
│       │   ├── Inventory.jsx    # Inventory management
│       │   ├── Stock.jsx        # Stock overview
│       │   ├── Sales.jsx        # Sales management
│       │   ├── Billing.jsx      # Billing & invoices
│       │   ├── Customers.jsx    # Customer management
│       │   ├── CustomerModal.jsx # Customer detail modal
│       │   ├── Suppliers.jsx    # Supplier management
│       │   ├── PurchaseOrders.jsx # Purchase orders
│       │   ├── Predictions.jsx  # AI demand predictions
│       │   ├── Reports.jsx      # Reports & analytics
│       │   ├── ChatBot.jsx      # AI pharmacy assistant
│       │   ├── NotificationCenter.jsx # Alerts & notifications
│       │   ├── QuickActions.jsx # Dashboard quick actions
│       │   ├── RecentSalesTable.jsx   # Recent sales widget
│       │   └── MonthlySalesTrend.jsx  # Sales trend chart
│       ├── constants/
│       │   └── medicine.js      # Medicine-related constants
│       ├── contexts/
│       │   └── ThemeContext.jsx  # Dark/Light theme provider
│       └── services/
│           └── api.js           # Backend API service layer
```

## Getting Started

### Prerequisites
- Python 3.9+
- Node.js 16+
- Docker Desktop
- Git

### Setup
1. Clone the repository
2. Run `docker-compose up` to start all services
3. Access the frontend at `http://localhost:5173`
4. Access the backend API at `http://localhost:8000`

## License
This project is for educational purposes.
