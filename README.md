# 🏛️ BS Marble Karachi

A real-time marble marketplace web app where customers can browse categories, explore featured marbles, and place orders instantly. It includes an admin panel for managing products, orders, users, and store settings.

🌐 **Live Demo:** [bsmarble.netlify.app](https://bsmarble.netlify.app/) &nbsp;•&nbsp; 🚀 **Also on Railway:** [homebase-finder-pro-production.up.railway.app](https://homebase-finder-pro-production.up.railway.app/)

![BS Marble Karachi - Home](screenshots/home.png)

## ✨ Features

**Customers**
- Browse 5 categories: Italian Marble, Pakistani Marble, Granite, Onyx, and Travertine
- Search and filter by category, color, usage, and newest
- Price per sqft and stock status (In Stock / Limited) on every product
- Cart, sign up / login, and standard or bulk orders
- Calculator page and a WhatsApp contact button

**Admin Panel**
- Dashboard with total orders, pending, delivered, total sales, and charts
- Manage products, categories, orders, and users (with role control)
- Store settings: organization name, WhatsApp number, service area, and delivery info

**Platform**
- Role-based access control (Admin, Manager, Member, Customer)
- Real-time data sync with Supabase Realtime
- Responsive design for mobile, tablet, and desktop

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS, shadcn/ui |
| Backend & Database | Supabase (Auth, PostgreSQL, Realtime) |
| Built with | Lovable |
| Deployment | Netlify (frontend), Railway |
| Version Control | GitHub |

## 🗄️ Database

10 tables in Supabase PostgreSQL: `products`, `categories`, `orders`, `order_items`, `cart`, `profiles`, `user_roles`, `reviews`, `notifications`, and `app_settings`.

## 🚀 Run Locally

```bash
git clone https://github.com/Mubarak-Sharif/homebase-finder-pro.git
cd homebase-finder-pro
npm install
npm run dev
```

Create a `.env` file with your own Supabase project values:

```
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_anon_key
```

## 👤 Author

**Mubarak Sharif**  
Data Analyst | Power BI • SQL • Excel • Python  
🔗 [LinkedIn](https://www.linkedin.com/in/mubarak-sharif) • 💻 [GitHub](https://github.com/Mubarak-Sharif)
