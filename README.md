# Eventa – Smart Event Ticketing & Booking Platform

**Eventa** is a complete digital ticketing and event management system that allows organizers to create, manage, and sell tickets for concerts, conferences, and social events.  
Users can browse events, make payments, and check in using QR codes — all from one app.

---

### 🎫 Key Features
- Event creation and management  
- Online ticket sales and payment processing  
- QR code check-in system for attendees  
- Dynamic pricing and seat allocation  
- Push and email notifications for reminders  
- Analytics dashboard for event organizers  
- Real-time booking status  

---

### 🧠 Tech Stack
| Layer | Technology |
|-------|-------------|
| **Frontend (Web + Mobile)** | Flutter |
| **Backend API** | Node.js + Express |
| **Database** | MongoDB (Atlas / ReinHost Cloud) |
| **Payments** | Paystack / Flutterwave |
| **Notifications** | Firebase / SMTP |
| **Hosting** | ReinHost VPS / cPanel |

---

### 🧩 System Architecture
Attendees & Organizers → Flutter App (Mobile + Web)
│
│──> Node.js REST API (ReinHost VPS)
│
│──> MongoDB (Cloud Database)
│
│──> Payment Gateway (Paystack / Flutterwave)
│
└──> Firebase (Push Notifications) / SMTP (Emails)


---

### 🔐 Security & User Roles
- **Organizers:** create events, manage sales, track attendees  
- **Users:** purchase tickets, view event details, receive notifications  
- JWT token authentication for secure sessions  
- HTTPS communication & encrypted QR verification  

---

### 🧾 Status
**Concept build for portfolio demonstration.**  
Eventa represents a modern digital ticketing system integrating payments, QR check-ins, and analytics for event organizers.

---

### 👨🏽‍💻 Developer
**James Friday**  
📧 jamesfriday007@gmail.com  
🌐 GitHub: [https://github.com/CityRock007](https://github.com/CityRock007)
