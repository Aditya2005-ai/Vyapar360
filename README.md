📦 VyapaarMitra

Your AI-powered Digital Business Assistant

🚀 Overview

VyapaarMitra is a free, AI-powered digital assistant designed for small and medium businessmen in India.
It helps shopkeepers and traders manage inventory, customers, suppliers, taxes, and government schemes, while providing AI-based business insights and advisory in English + Hindi.

Our goal is to empower local entrepreneurs with simple, smart, and multilingual digital tools.

✨ Features

✅ Inventory Management

Track stock levels, expiry dates, and top-selling items.

Low-stock alerts & smart re-order suggestions.

✅ CRM (Customer Relationship Management)

Manage customer records, loyalty scores, and frequent buyers.

Personalized offers & notifications.

✅ Supplier Management

Track supplier reliability and past orders.

Quick re-order option.

✅ Business Insights Dashboard

Visual charts for sales vs expenses.

Profit margin analysis & seasonal demand prediction.

✅ Government Schemes Simplified

Easy-to-understand summaries of schemes and bills.

AI-powered matching of schemes to your business type.

✅ Advisory AI (Your Personal Business Expert)

Ask questions about business growth, expansion, or challenges.

Multilingual support (English + Hindi).

✅ Notifications

Low stock, near expiry, tax reminders, and scheme updates.

✅ Offline + Online Sync

Works without internet. Syncs automatically when online.

🛠️ Tech Stack

Frontend: React + TailwindCSS (Vercel)
Backend: Firebase (Firestore, Auth, Cloud Functions, FCM)
Database: Firestore (serverless, offline-first)
AI Advisory: Google Gemini API (Free Tier)
Visualization: Recharts / Chart.js
Hosting: Vercel (Frontend), Firebase Hosting (Backup)

⚡ Installation

Clone the repo

git clone https://github.com/your-username/vyapaarmitra.git
cd vyapaarmitra


Install dependencies

npm install


Set up Firebase

Create a Firebase project at Firebase Console
.

Enable Authentication (Email/Google/Phone).

Enable Firestore Database.

Enable Firebase Cloud Messaging.

Download firebase-config.json and add it to your project.

Run the app

npm run dev

📊 Demo Flow

Shopkeeper logs in (Firebase Auth).

Adds stock → system tracks quantity & expiry.

Low stock → notification triggered via FCM.

Dashboard shows sales trends & top-selling items.

Advisory AI answers questions about schemes & business growth.

🎯 Future Scope

Mobile App (React Native/Flutter).

WhatsApp/SMS integration for notifications.

Multi-language expansion (regional languages).

GST filing automation.

👨‍💻 Team

[Your Name] – Developer & AI Integration

[Teammate’s Name] – Frontend/UI

[Teammate’s Name] – Backend/Database

🌟 Acknowledgements

Firebase

Google Gemini

Recharts

Hackathon mentors & organizers 🚀
