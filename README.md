<div align="center">

# Blog Web App

**A responsive blogging platform built with React and Vite, using Appwrite for authentication, database and file storage.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_Site-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://blog-webapp-xi.vercel.app/)

[![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite_6-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=for-the-badge&logo=redux&logoColor=white)](https://redux-toolkit.js.org/)
[![React Router](https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)](https://reactrouter.com/)
[![React Hook Form](https://img.shields.io/badge/React_Hook_Form-EC5990?style=for-the-badge&logo=reacthookform&logoColor=white)](https://react-hook-form.com/)
[![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white)](https://motion.dev/)
[![TinyMCE](https://img.shields.io/badge/TinyMCE-335DFF?style=for-the-badge)](https://www.tiny.cloud/)
[![Appwrite](https://img.shields.io/badge/Appwrite-FD366E?style=for-the-badge&logo=appwrite&logoColor=white)](https://appwrite.io/)

[Live Demo](https://blog-webapp-xi.vercel.app/) •
[Features](#features) •
[Tech Stack](#tech-stack) •
[Architecture](#architecture) •
[Getting Started](#getting-started) •
[Structure](#project-structure)

</div>

---

## Overview

Blog Web App lets users sign up, write rich-text articles with a featured image, and publish them for others to read. Appwrite handles user accounts, stores posts in a database collection and keeps images in a storage bucket, so the project runs as a single front-end app with no custom server. It is deployed on Vercel.

**Live:** [blog-webapp-xi.vercel.app](https://blog-webapp-xi.vercel.app/) · **Source:** [github.com/ghanshyamhadiya/Blog-web](https://github.com/ghanshyamhadiya/Blog-web)

## Features

- **Authentication** — sign up, log in and log out with Appwrite email/password sessions, available as pages and as header modals.
- **Protected routes** — creating, editing and listing posts requires login; login/signup pages redirect signed-in users home.
- **Rich text editor** — write posts with TinyMCE.
- **Full CRUD** — create, read, update and delete posts.
- **Featured images** — upload an image to Appwrite Storage; it is replaced on edit and removed when the post is deleted.
- **Auto-generated slugs** — the URL slug is generated from the title and used as the post ID.
- **Post status** — mark posts as `active` or `inactive`.
- **Author-only actions** — only the author of a post sees the edit and delete controls, with a confirmation dialog before deleting.
- **Search** — filter posts by title on the All Posts page.
- **Reading time** — each post shows an estimated reading time and publish date.
- **Animations** — page and component transitions with Framer Motion, plus scroll-triggered fade-ins on post content.
- **Responsive layout** — Tailwind CSS styling with a collapsible mobile navigation menu.
- **Global auth state** — Redux Toolkit stores the current user session.

## Tech Stack

| Layer | Technology |
| --- | --- |
| UI library | React 19 |
| Build tool | Vite 6 |
| Routing | React Router 7 |
| State management | Redux Toolkit + React Redux |
| Forms | React Hook Form |
| Rich text | TinyMCE (`@tinymce/tinymce-react`), rendered with `html-react-parser` |
| Styling | Tailwind CSS 3 + `@tailwindcss/typography` |
| Animation | Framer Motion |
| Icons | Lucide React |
| Backend-as-a-Service | Appwrite (Auth, Databases, Storage) |
| Hosting | Vercel (SPA rewrites in `vercel.json`) |

## Architecture

```mermaid
flowchart LR
    User["Browser"] --> Router["React Router"]
    Router --> Pages["Pages<br/>Home · Post · AllPosts · AddPost · EditPost · Login · Signup"]
    Pages <--> Store[("Redux store<br/>auth slice")]
    Pages --> AuthSvc["authService<br/>src/appwrite/auth.js"]
    Pages --> DataSvc["service<br/>src/appwrite/config.js"]

    subgraph Appwrite
        Account["Account<br/>(sessions)"]
        DB[("Database<br/>posts collection")]
        Bucket[("Storage<br/>image bucket")]
    end

    AuthSvc --> Account
    DataSvc --> DB
    DataSvc --> Bucket
```

### Routes

| Path | Page | Access |
| --- | --- | --- |
| `/` | Home | Public |
| `/login` | Login | Guests only |
| `/signup` | Signup | Guests only |
| `/all-posts` | All Posts (with search) | Logged in |
| `/add-post` | Create post | Logged in |
| `/edit-post/:slug` | Edit post | Logged in |
| `/post/:slug` | Read post | Public |

## Project Structure

```text
Blog-web/
├── public/                 # Static assets (logo)
├── src/
│   ├── appwrite/
│   │   ├── auth.js         # AuthService: sign up, login, current user, logout
│   │   └── config.js       # Service: post CRUD, file upload/delete/preview
│   ├── components/         # Header, Footer, PostForm, RTE, PostCard, inputs, auth layout
│   ├── config/conf.js      # Reads VITE_* environment variables
│   ├── pages/              # Home, Post, AllPosts, AddPost, EditPost, Login, Signup
│   ├── store/              # Redux store and auth slice
│   ├── App.jsx             # Loads current user, renders Header/Outlet/Footer
│   └── main.jsx            # Router setup and Redux provider
├── index.html
├── tailwind.config.js      # Tailwind theme, custom animations, typography plugin
├── postcss.config.js
├── vite.config.js
├── vercel.json             # Rewrites all paths to index.html for client-side routing
└── package.json
```

## Getting Started

### Prerequisites

- **Node.js v18+** and npm
- An **Appwrite** project (Appwrite Cloud or self-hosted) with:
  - A **database** and a **collection** for posts with the attributes `title`, `content`, `featuredImage`, `status` and `userId`
  - A **storage bucket** for featured images
  - Your web app's domain (e.g. `localhost`) added as a platform
- A **TinyMCE** API key from [tiny.cloud](https://www.tiny.cloud/)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/ghanshyamhadiya/Blog-web.git
cd Blog-web

# 2. Install dependencies
npm install
```

### Environment Variables

Create a `.env` file in the project root (it is listed in `.gitignore`):

| Variable | Description |
| --- | --- |
| `VITE_APPWRITE_URL` | Appwrite API endpoint |
| `VITE_APPWRITE_PROJECT_ID` | Appwrite project ID |
| `VITE_APPWRITE_DATABASE_ID` | Database ID |
| `VITE_APPWRITE_COLLECTION_ID` | Posts collection ID |
| `VITE_APPWRITE_BUCKET_ID` | Storage bucket ID for images |
| `VITE_TINY_API` | TinyMCE API key |

### Run

```bash
npm run dev
```

Then open the local URL printed by Vite (by default `http://localhost:5173`).

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build for production into `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Deployment

The app is deployed on **Vercel**. `vercel.json` rewrites every path to the app entry so React Router can handle deep links like `/post/:slug`. Add the environment variables above in the Vercel project settings and add the Vercel domain as a platform in Appwrite.

---

<div align="center">

### Author

**Ghanshyam Hadiya**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/ghanshyam-hadiya-13971b2bb/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ghanshyamhadiya)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://ghanshyamhadiya.vercel.app/)

</div>
