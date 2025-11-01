# ⚡ Pageflux

**Pageflux** is a lightweight, modern **React framework** inspired by **Next.js** for building **high-performance Server-Side Rendered (SSR)** and **Statically Generated (SSG)** applications.  

It’s built on top of **Vite**, **Express**, and **Node.js**, offering a fast live development experience and a powerful, flexible API for data fetching and rendering.

---

## ✨ Core Features

- ⚡ **Modern Tooling:** Powered by **Vite** for blazing-fast dev server and optimized builds.  
- 🧩 **Flexible Rendering:** Supports both **SSR** and **SSG** per-page.  
- 🔄 **Next.js-style Data Fetching:**  
  - `getPropsOnServer` → for **SSR**  
  - `getStaticProps` → for **SSG**  
- 🕒 **Static Caching & Revalidation:** Built-in `stale-while-revalidate` support.  
- 📦 **Optimized Builds:** Bundle caching and tree-shaking out of the box.  
- 🧭 **Dynamic Routing:** File-based routing for `.js`, `.jsx`, `.ts`, and `.tsx`.  
- 🧠 **SEO & Meta Handling:** Easily manage `<head>` tags using `getPageMeta`.  
- 🔒 **Secure Environment Variables:** Expose only variables prefixed with `PAGEFLUX_PUBLIC_`.  
- ❌ **Custom Error Pages:** Full control over 404 & 500 pages using `_error.js`.  
- 🪶 **Simple Data Access:** Access server-fetched data with the `useInitialData` hook.  

---

## 🛠️ Tech Stack

| Component | Technology |
|------------|-------------|
| **Core** | React |
| **Bundler / Dev Server** | Vite |
| **Backend Server** | Node.js, Express |
| **File Types Supported** | `.js`, `.jsx`, `.ts`, `.tsx` |

---

## 🚀 Installation & Setup

### Using CLI

```bash
# Create a new Pageflux project
npx create-pageflux-app my-pageflux-project

# Navigate into your project
cd my-pageflux-project

# Start the dev server
npm run dev

# 1. Create a project folder
mkdir my-pageflux-project
cd my-pageflux-project

# 2. Initialize package.json
npm init -y

# 3. Install dependencies
npm install pageflux react react-dom

# 4. Create required folders
mkdir -p src/pages

"scripts": {
  "dev": "pageflux dev",
  "build": "pageflux build",
  "start": "pageflux start"
}

npm run dev

📁 Project Structure

Pageflux.
├── src/
│   ├── pages/
│   │   ├── _error.js         # Optional: Custom error page
│   │   ├── index.js          # Route: /
│   │   └── about.js          # Route: /about
│   ├── components/
│   │   └── Header.js
│   └── utils/
│       └── ...
├── .env
└── package.json

📖 API & Usage
🧩 Page Components & Data Fetching

Each file inside src/pages is a route.
Pages are React components exported as default. You can also export special functions for data fetching and SEO.

Example
// src/pages/index.js

import useInitialData from "pageflux/hooks/useInitialData";

const HomePage = () => {
  const initialData = useInitialData();

  return (
    <div>
      <h1>{initialData.title}</h1>
      <p>This page was rendered on the server!</p>
      <p>Public Env Var: {process.env.PAGEFLUX_PUBLIC_API_URL}</p>
    </div>
  );
};

export default HomePage;

Data Fetching Options
Option A — Server-Side Rendering (SSR)

Runs on every request.
export const getPropsOnServer = async (context) => {
  // context: { req, res, cookies, query, env }
  console.log("Running on server for every request!");

  const res = await fetch("https://api.example.com/data");
  const json = await res.json();

  return { title: json.title }; // accessible via useInitialData()
};
Option B — Static Site Generation (SSG)

Runs at build time.
export const getStaticProps = async (context) => {
  console.log("Running at build time!");

  return {
    revalidate: 60, // Optional: Re-generate every 60s
    title: "This is a static page",
  };
};

🧭 SEO & Meta Data
🧭 SEO & Meta Data

Add <head> tags using getPageMeta.


export const getPageMeta = () => {
  return {
    title: "My Awesome Home Page",
    meta: [
      { name: "description", content: "Welcome to my Pageflux site." },
      { name: "viewport", content: "width=device-width, initial-scale=1.0" },
    ],
    links: [
      { rel: "stylesheet", href: "https://my-cdn.com/styles.css" },
    ],
  };
};

🔐 Environment Variables

Use a .env file at the root of your project.
# Server-only variable
DATABASE_URL=...

# Exposed to both server and client
PAGEFLUX_PUBLIC_API_URL=https://api.example.com

All variables are available in server-side functions (getPropsOnServer, getStaticProps).

Only those prefixed with PAGEFLUX_PUBLIC_ are available on the client.

🚨 Custom Error Pages

Create a src/pages/_error.js file for handling 404 and 500 errors.
// src/pages/_error.js
const ErrorComponent = ({ statusCode, error }) => {
  return (
    <div>
      <h1>{statusCode}</h1>
      <p>
        {statusCode === 404
          ? "Page not found."
          : "Something went wrong."}
      </p>
      {error && <pre>{error}</pre>}
    </div>
  );
};

export default ErrorComponent;

Client-Side vs Server-Side Detection

Use the following check:
if (typeof window === "undefined") {
  // Server
} else {
  // Client
}
Building & Deployment

Build and run your app in production:
# 1. Build the application
npm run build

# 2. Start the production server
npm run start

Your Pageflux app is now optimized and ready to serve!


🧰 License

MIT License © 2025 Pageflux Contributors

💬 Feedback & Contributions

Found a bug or have an idea?
Open an issue or submit a PR — contributions are always welcome! 🚀
 uses file-system based routing. All pages must live in src/pages.