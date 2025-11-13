# **ERP Integrated Console — Shipping, Payments & Live Tracking**

A fully interactive **ERP web console** built using vanilla HTML, CSS, JavaScript, Bootstrap, Chart.js, and jsPDF.
This project simulates a complete **Order → Shipping → Payment → Tracking** workflow with real-time UI interactions and mock API engines.

---

## 🚀 **Features**

### ✅ **1. Invoice & Orders Module**

* View all ERP orders with filters
* Ready-to-Pick & Shipped statuses
* Bulk Mark Shipped option
* Export Orders as JSON
* Detailed order items

---

### ✅ **2. Shipping Module**

**Multi-Step Shipping Workflow**

1. **Header Entry**
2. **Detailed Entry (Weight, Dimensions, Priority, Insurance)**
3. **Item-Level Shipping Qty Adjustments**
4. **Shipment Creation**

**Automatic Functions:**

* Auto-generate tracking number
* Auto-update order status to *Shipped*
* Save shipment in mock storage
* Generate **Label PDF**
* Generate **Packing Slip PDF**

---

### 🔴 **3. Live Tracking Engine (Auto & Manual)**

Every shipment automatically enters a real-time tracking cycle:

| Stage            | Description              |
| ---------------- | ------------------------ |
| label_created    | Label generated          |
| in_transit       | Shipment picked up       |
| out_for_delivery | Vehicle out for delivery |
| delivered        | Shipment delivered       |

**Includes:**

* Auto status update every 10 seconds
* Manual Refresh button
* Timeline updates
* Map Animation (Truck moving from origin → destination)
* Sound notification (ding)
* Toast alerts

---

### 💳 **4. Payments Module**

* Payment fetching (mock random generator)
* Supports UPI / Card payments
* Status colors: succeeded / pending / failed
* Reconciliation engine
* Payment receipt PDF generation
* Multi-filter controls (date, status)

---

### 🌐 **5. Webhook Simulator**

Supports mock webhook testing for:

* **Shippo** (shipment status updates)
* **Stripe** (payment received events)

Includes:

* JSON input
* Live log area
* Auto status updates
* Dashboard updates

---

### 📊 **6. Dashboard**

* Total Orders
* Total Shipments
* Payments Overview
* Delivered Shipments
* Event Log
* Charts generated using **Chart.js**

---

## 🛠️ **Tech Stack**

**Frontend**

* HTML5
* CSS3
* JavaScript (Vanilla)
* Bootstrap 5
* Chart.js
* jsPDF

**Storage**

* LocalStorage (Mocked ERP Database)

---

## 📦 **File Structure**

```
/ERP-Console
│── index.html               # Main file (single-page app)
│── /assets
│     └── icons, css, js     # Optional assets
│── README.md
```

---

## ⚙️ **How It Works**

1. Load the page → State auto-seeded in LocalStorage
2. User selects **Invoice** → Opens order list
3. Click *Ship* → Opens Shipping workflow
4. Save Shipping →

   * Creates shipment
   * Shows shipment summary
   * Triggers live tracking
5. Payment module fetches mock payments
6. Webhooks update shipments & payments instantly

Everything is fully simulated without a backend.

---

## 📖 **Why This Project Is Useful**

This console demonstrates:

* ERP-to-logistics workflow
* API simulation
* Frontend-only real-time UI engine
* Logistics tracking design
* Payment ordering flow
* Webhook consumption logic
* Dashboard analytics in a static app

Perfect for:

* ERP demo presentations
* Pre-sales engineering
* Client POC
* Portfolio showcase
* Training new developers

---

## 📌 **Future Enhancements**

* Real API integration (Shippo/Stripe/WooCommerce ERP)
* User login roles
* Server-based storage
* Multi-carrier rate comparison
* Email/SMS gateway integration


