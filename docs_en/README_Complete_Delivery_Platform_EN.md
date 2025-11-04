# – Complete Delivery Platform

An integrated ecosystem to manage restaurant orders, kitchen workflows, and real-time deliveries — designed for modern food businesses that need control, automation, and efficiency.

---

## 🚀 About the Project

The **Complete Delivery Platform** consists of **five integrated modules** working together to handle every stage of the delivery process — from customer order to final delivery confirmation.

### Main Modules
1. 🛍️ **Customer App** – Web or mobile app where users place their orders.  
2. 🧾 **Counter (POS)** – Manages and accepts in-store and delivery orders.  
3. 👨‍🍳 **Kitchen** – Displays accepted orders and tracks cooking progress.  
4. 🚴 **Driver App** – Handles deliveries with real-time GPS tracking.  
5. 🧠 **Admin Panel** – Full dashboard with reports, product management, finances, and configuration tools.

---

## 🔄 Workflow Overview

### Flow Diagram (Text Version)

```
Customer → Places an order (Web or Mobile)
     ↓
Counter → Receives and accepts the order
     ↓
Kitchen → Prepares the order
     ↓
Driver → Picks up and starts delivery (GPS Tracking)
     ↓
Customer → Receives and confirms the delivery
```

### Payment Options
Customers can choose between:
- 💶 **Cash**
- 💳 **Card (via MBWay, Stripe, or in-person terminal)**

> When paying by cash, restaurants only receive payment upon successful delivery.

---

## 🧩 System Architecture

The platform follows a **unified API architecture** (Node.js + PostgreSQL) with independent frontends for each module.

### Structure

```
/api                 → Central backend (Node.js / Express / PostgreSQL)
/admin               → Owner dashboard (React Web)
/counter             → POS system (React Web)
/kitchen             → Kitchen display system (React Web)
/driver              → Delivery app (React Native)
/customer            → Customer app or PWA (React Native or Next.js)
/assets              → Images, icons, logos, banners (S3 + CDN)
```

---

## ⚙️ Core Technologies

| Layer | Technologies |
|--------|---------------|
| **Backend** | Node.js, Express, PostgreSQL, Prisma/Knex, Redis, Socket.IO |
| **Frontend (Web)** | React, TailwindCSS, Zustand/Redux, Axios |
| **Mobile** | React Native (Customer & Driver Apps) |
| **Infrastructure** | Docker, Nginx, AWS S3, CloudFront, PM2, GitHub Actions (CI/CD) |
| **Payments** | MBWay, Stripe, Adyen |
| **Authentication** | JWT + Refresh Tokens |
| **Live Tracking** | WebSocket + Native GPS |
| **Media Uploads** | Integrated Appearance Service (logos & banners) |

---

## 🎨 Customization & Appearance

The platform includes a dedicated **Appearance Service**, allowing the owner to upload the logo, banners, change theme colors, and customize the store name.

📄 Full documentation:  
[`Pitombo_Appearance_Docs.zip`](./Pitombo_Appearance_Docs.zip)

---

## 📊 Admin Panel (Owner Dashboard)

Core Features:
- Sales history and analytics.  
- Financial reports and cash closing.  
- Product, category, and promotion management.  
- Delivery zones, drivers, and kitchen control.  
- Customer feedback and loyalty programs.  
- Store settings: location, hours, integrations, and appearance.

---

## 🔧 Counter & Kitchen Modules

- **Counter (POS)** – Accepts and manages in-store and delivery orders.  
- **Transfer Option** – Convert pickup orders to delivery with a single click.  
- **Quick Toggle** – Open or close the store directly from the dashboard.  
- **Kitchen Screen** – Displays order queue: *new*, *in progress*, *ready*, *delivered*.  
- Customer comments appear **bold and red** (e.g., “no onions”).

---

## 📍 Delivery Tracking

- Real-time GPS tracking from the driver’s app.  
- Customers can follow the delivery live on the map.  
- Automated notifications for each order status:  
  - Order accepted  
  - Out for delivery  
  - Delivered successfully

---

## 💾 Database Overview

| Table | Description |
|---------|-------------|
| `users` | Customers, admins, and drivers |
| `orders` | Orders and their statuses |
| `order_items` | Items included in each order |
| `products` | Menu items and add-ons |
| `categories` | Product categories |
| `payments` | Payment records and methods |
| `store_assets` | Logos, banners, and images |
| `appearance_versions` | Appearance version snapshots |
| `delivery_zones` | Delivery coverage areas |
| `settings` | Store configurations |

---

## 🚀 Deployment & Environment

### 1. Development
```bash
git clone https://github.com/yourproject/delivery-platform
cd api
npm install
npm run dev
```

### 2. Production (Docker + PM2 Example)
```bash
docker compose up -d
pm2 start ecosystem.config.js
```

### 3. Environment Variables Example
```
PORT=3000
DB_CONN=postgres://user:pass@host:5432/delivery
AWS_REGION=eu-west-1
AWS_ACCESS_KEY_ID=YOUR_KEY
AWS_SECRET_ACCESS_KEY=YOUR_SECRET
S3_BUCKET_NAME=delivery-assets
JWT_SECRET=secret_key
MAX_UPLOAD_MB=8
```

---

## 🗺️ Version Roadmap

| Phase | Description | Status |
|--------|--------------|--------|
| **MVP** | Orders, counter, kitchen, and manual delivery | ✅ Completed |
| **v1.0** | GPS tracking and automatic payments | 🟢 In development |
| **v2.0 Pro** | Multi-store, analytics, loyalty system, native apps | 🔜 Planned |

---

## 🔐 Security & Best Practices

- All critical endpoints require JWT authentication.  
- Uploads are validated (file size & MIME type).  
- All admin actions are logged for auditing.  
- Sensitive data is stored securely in environment variables.  
- HTTPS required in production.  

---

## 🧭 License

Distributed under the **MIT License**.  
Free to use, modify, and distribute with proper credit.

---

## ✨ Conclusion

The **Complete Delivery Platform** is built for restaurants and delivery businesses seeking a unified, scalable, and modern solution.  
Its modular design ensures smooth communication between all parts of the system while allowing easy expansion for future features.

