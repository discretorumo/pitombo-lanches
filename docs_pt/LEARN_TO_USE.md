# LEARN TO USE — Quick User Guide (Admin, Counter, Kitchen, Driver, Customer)

This short guide teaches the main workflows and how to use/test the system locally.

## 1) Admin (Owner)
- Login with admin user (create via seed or DB).  
- **Appearance**: go to Settings → Appearance to upload logo, banners, edit store name and theme colors. Use the preview to see changes.  
- **Catalog**: create categories and products. Each product can have add-ons and photos. Title max 100 characters.  
- **Finance**: view reports, cash closings and create manual financial entries.  
- **Users**: invite staff and drivers, assign roles (admin, cashier, cook, driver).

## 2) Counter (PDV)
- Open POS page. Create quick orders or accept incoming online orders.  
- Toggle “Open / Close store” from the header without changing the system clock.  
- Transfer an order from Pickup (retirada) to Delivery when customer requests.  
- Pre-select payment method (Cash or Card).

## 3) Kitchen
- Kitchen screen shows incoming accepted orders. Orders with special comments appear highlighted in red and bold.  
- Mark items as *In preparation*, *Ready*, *Completed*. This updates the order status across modules.

## 4) Driver App
- Drivers receive tokens / login and see assigned deliveries.  
- Live GPS tracking: driver app shares location; customers can see the position live on the map.  
- Driver marks pickup and delivery completion; if cash was chosen, they collect payment on delivery.

## 5) Customer App (PWA or Mobile)
- Customers browse categories, add products to cart, add comments (e.g. no onion). Comments appear in red on kitchen.  
- Checkout flow: choose address, payment method and confirm. Notifications inform when the order is accepted and when driver is assigned.

## 6) Testing common scenarios
1. Place order as a customer (test user).  
2. Accept order in Counter (PDV).  
3. Verify order appears in Kitchen (special comments visible).  
4. Assign a driver and check driver app receives the job.  
5. Follow live GPS and complete delivery.  
6. Confirm that payment (cash) is collected by driver if applicable.

## 7) Troubleshooting tips
- Upload fails: check `.env` S3 keys and `S3_PUBLIC_URL_BASE`.  
- Images not showing in frontend: check CORS and CloudFront invalidation.  
- New logo not visible: cache-bust by adding `?v=<timestamp>` to the URL or restart the frontend for testing.

## 8) Learning resources (recommended)
- Node.js & Express basics — official docs.  
- React & React Native tutorials (freeCodeCamp / official docs).  
- PostgreSQL basic queries and migration tools (Prisma / Knex).  
- AWS S3 and CloudFront official guides for asset hosting.

---
If you'd like, I can prepare a short video script (5–7 steps) showing how to: upload a logo, create a product, accept an order and follow a delivery. I can also create step-by-step screenshots for the admin panel. Tell me which you prefer and I will prepare it.
