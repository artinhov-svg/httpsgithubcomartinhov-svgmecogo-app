# MeCOGO - Bilingual Goal Mapping & Accountability Tracker

A comprehensive SaaS platform for goal setting, habit tracking, and accountability coaching with bilingual support (English/Persian).

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ 
- Yarn package manager
- Supabase account

### Installation

1. **Clone and install dependencies:**
```bash
git clone <your-repo>
cd mecogo
yarn install
```

2. **Environment Setup:**
   - Copy `.env` file and add your Supabase credentials
   - Get your Supabase URL and anon key from your Supabase dashboard

3. **Database Setup:**
   - Go to your Supabase project
   - Open SQL Editor
   - Run the contents of `database/schema.sql`

4. **Start development server:**
```bash
yarn dev
```

## 🗄️ Database Setup Guide

### Step 1: Create Supabase Project
1. Go to [supabase.com](https://supabase.com)
2. Create new project
3. Copy your project URL and anon key

### Step 2: Run Database Schema
1. Open Supabase Dashboard → SQL Editor
2. Copy and run `database/schema.sql`
3. This creates all tables, indexes, and security policies

### Step 3: Configure Environment
```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
```

## 🌟 Features

### ✅ Implemented
- **Bilingual UI** (English/Persian with RTL support)
- **Authentication** (Supabase Auth)
- **Goals Management** (CRUD operations)
- **Habits Tracking** (Daily/weekly/monthly)
- **Dashboard Analytics** (Progress charts, stats)
- **Responsive Design** (Mobile/tablet/desktop)
- **Database Integration** (Full Supabase setup)

### 🔄 Database Schema
- **Users** - User profiles and preferences
- **Goals** - Goal management with progress tracking
- **Tasks** - Sub-tasks linked to goals
- **Habits** - Recurring habit tracking
- **Progress Logs** - Completion history
- **Accountability** - Coach-client relationships
- **Badges** - Gamification system
- **Subscriptions** - Plan management
- **Translations** - Multi-language content

## 🛠️ Tech Stack

- **Frontend:** React 19, TypeScript, Tailwind CSS
- **Backend:** Supabase (PostgreSQL, Auth, Realtime)
- **Animation:** Framer Motion
- **Charts:** Recharts
- **Internationalization:** react-i18next
- **Icons:** Lucide React

## 📱 Language Support

- **English (LTR)** - Full UI translation
- **Persian/Farsi (RTL)** - Complete RTL layout support
- **Font Support:** Inter (English), Vazirmatn (Persian)
- **Dynamic Language Switching** - Real-time UI updates

## 🔐 Authentication & Security

- **Supabase Auth** - Email/password authentication
- **Row Level Security (RLS)** - Data access control
- **JWT Tokens** - Secure session management
- **Privacy Policies** - User data protection

## 📊 Database Relationships

```
USERS → GOALS → TASKS
USERS → HABITS → PROGRESS_LOGS
USERS ↔ ACCOUNTABILITY (coach-client)
USERS → BADGES
USERS → SUBSCRIPTIONS
```

## 🚀 Deployment

1. **Build production:**
```bash
yarn build
```

2. **Deploy to Netlify:**
   - Use the Publish button in your development environment
   - Configure environment variables in Netlify dashboard

3. **Post-deployment:**
   - Update Supabase auth settings with your domain
   - Configure email templates (if needed)

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

For support and questions:
- Check the documentation
- Open an issue on GitHub
- Contact the development team

---

**MeCOGO** - Empowering goal achievement through technology and accountability! 🎯
