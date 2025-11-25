# How to Host Your EduFocus App

Since your application is built with **Vite + React** and uses a **Mock Backend** (running entirely in the browser), it is very easy to host for free using services like **Vercel** or **Netlify**.

> [!IMPORTANT]
> **Live Class Limitation**: Your current "Live Class" feature uses `BroadcastChannel`, which **only works between tabs on the SAME device**.
> If you host this and try to connect from a different computer (e.g., Teacher on Laptop, Student on Phone), the video stream **will not work**.
> To make it work across devices, you would need a real backend server (WebRTC/Socket.io), which is a more advanced setup.

---

## Option 1: Vercel (Recommended)
Vercel is the creators of Next.js and provides excellent support for Vite apps.

### Method A: Drag and Drop (Easiest)
1.  Open your terminal in the project folder and run:
    ```bash
    npm run build
    ```
    This will create a `dist` folder in your project directory.
2.  Go to [vercel.com](https://vercel.com) and sign up/login.
3.  On your dashboard, click **"Add New..."** -> **"Project"**.
4.  Drag and drop the `dist` folder from your computer into the Vercel window.
5.  Vercel will deploy it instantly and give you a URL (e.g., `miniprojectbhagya.vercel.app`).

### Method B: Connect to GitHub (Best for updates)
1.  Push your code to a GitHub repository.
2.  Go to [vercel.com](https://vercel.com) -> **"Add New..."** -> **"Project"**.
3.  Click **"Import"** next to your GitHub repository.
4.  Vercel will detect "Vite" automatically.
5.  Click **"Deploy"**.
    *   *Now, every time you push code to GitHub, Vercel will automatically update your website!*

---

## Option 2: Netlify

1.  Open your terminal and run:
    ```bash
    npm run build
    ```
2.  Go to [netlify.com](https://www.netlify.com/) and sign up/login.
3.  Drag and drop the `dist` folder onto the "Sites" area in your dashboard.
4.  Netlify will deploy it instantly.

---

## Testing the Hosted App
1.  Open the **Teacher Dashboard** in one tab.
2.  Open the **Student Dashboard** in a **separate tab** (or a separate window).
3.  **Do not use Incognito mode** for the second tab if you want them to share the "Live Status" (since we use `localStorage`, they must share storage).
    *   *Note: `BroadcastChannel` works across tabs in the same browser profile.*
