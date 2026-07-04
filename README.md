<div align="center">

# 🎨 Admin Dashboard — Frontend

### Next.js 16 · TypeScript · Tailwind CSS · Framer Motion

A sleek, animated, and fully responsive admin dashboard interface — built for speed, clarity, and a premium user experience.

![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer-Motion-black?style=for-the-badge&logo=framer&logoColor=blue)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

</div>

---

## ✨ Highlights

- 🎬 **Smooth Animations Everywhere** — Powered by Framer Motion (page transitions, hover effects, animated preloader)
- 🔐 **Secure Token-based Auth** — Persisted session with Zustand + localStorage hydration
- 🖥️ **Modern Dashboard Layout** — Animated sidebar, sticky topbar, live notification dropdown
- ⚙️ **Full System Settings Panel** — Manage branding, SEO, and site configuration with live image previews
- 👤 **Profile Management** — Update info, avatar, and password from a clean tabbed interface
- 📄 **Dynamic Pages CRUD** — Modal-based create/edit flow with pagination and delete confirmation
- 🔔 **Real-time-ish Notifications** — Polling-based unread badge with mark-as-read and dropdown preview
- 📧 **Mail Configuration UI** — SMTP setup form with a built-in test-email sender
- 📊 **Live Dashboard Stats** — Real page/notification counts with skeleton loading states
- 🌙 **Dark, Professional Theme** — Consistent slate/indigo design system throughout

---

## 🏗️ Tech Stack

| Category           | Technology              |
| ------------------ | ----------------------- |
| Framework          | Next.js 16 (App Router) |
| Language           | TypeScript              |
| Styling            | Tailwind CSS            |
| Animation          | Framer Motion           |
| State Management   | Zustand                 |
| HTTP Client        | Axios                   |
| Notifications (UI) | react-hot-toast         |
| Icons              | Lucide React            |

---

## 📁 Project Structure

```
src/
├── app/
│   ├── auth/
│   │   └── login/page.tsx
│   ├── admin/
│   │   ├── layout.tsx
│   │   ├── dashboard/page.tsx
│   │   ├── settings/page.tsx
│   │   ├── profile/page.tsx
│   │   ├── pages/page.tsx
│   │   ├── notifications/page.tsx
│   │   └── mail-settings/page.tsx
│   └── layout.tsx
├── components/
│   ├── ui/          → Button, Input, Modal, Tabs, ImageUpload, ConfirmDialog
│   └── layout/       → Sidebar, Topbar, Preloader, AuthGuard
├── lib/
│   ├── axios.ts      → Configured API client with interceptors
│   └── store.ts       → Zustand auth store
└── types/
    └── index.ts        → Shared TypeScript interfaces
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js >= 18
- The backend API running (see backend README)

### Installation

```bash
# Clone the repository
git clone <your-repo-url> admin-frontend
cd admin-frontend

# Install dependencies
npm install

# Environment setup
cp .env.example .env.local
```

Set your API base URL in `.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000/api/admin
```

```bash
# Run the development server
npm run dev
```

The app will be available at `http://localhost:3000`

---

## 🔑 Default Login

| Field    | Value             |
| -------- | ----------------- |
| Email    | `admin@admin.com` |
| Password | `12345678`        |

---

## 🧭 Route Map

| Route                  | Description                    |
| ---------------------- | ------------------------------ |
| `/auth/login`          | Animated login screen          |
| `/admin/dashboard`     | Overview with live stats       |
| `/admin/settings`      | System & SEO configuration     |
| `/admin/profile`       | Profile & password management  |
| `/admin/pages`         | Dynamic page CRUD              |
| `/admin/notifications` | Full notification center       |
| `/admin/mail-settings` | SMTP configuration & test mail |

---

## 🎨 Design System

- **Background:** Slate 950 / 900
- **Accent:** Indigo 600
- **Success:** Emerald 400
- **Warning:** Yellow 400
- **Danger:** Red 500
- **Typography:** System sans-serif, clear hierarchy, generous spacing

---

## 🔐 Authentication Flow

1. User logs in → token stored in `localStorage` + Zustand store
2. `AuthGuard` wraps all `/admin/*` routes, redirecting unauthenticated users to `/auth/login`
3. Axios interceptor attaches the Bearer token to every request
4. On `401` response, the session is cleared and the user is redirected to login automatically

---

## 📄 License

This project is open-sourced software licensed under the [MIT license](LICENSE).

---

<div align="center">

Built with ❤️ using Next.js & Framer Motion

</div>
