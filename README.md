# 🤖 AI Ad Generator

An AI-powered web application for creating engaging advertisement content from simple user prompts.

The application provides a modern interface where users can generate video/ad content using AI-assisted workflows. It is built with **React, Vite, Tailwind CSS, and Supabase**.

---

## ✨ Features

* 🤖 AI-powered advertisement generation
* 📝 Prompt-based content creation
* 🎬 Video advertisement generation workflow
* 🎨 Modern and responsive user interface
* ⚡ Fast development and build using Vite
* 📱 Responsive design for different screen sizes
* 🎯 Simple and intuitive user experience
* 🔐 Supabase integration
* 💾 Backend/data storage using Supabase
* 🧩 Reusable React components
* 🎨 Tailwind CSS styling
* 🖼️ Lucide icons

---

## 🛠️ Tech Stack

### Frontend

* **React 18**
* **JavaScript / JSX**
* **HTML5**
* **Tailwind CSS**
* **Lucide React**

### Build Tool

* **Vite**

### Backend / Database

* **Supabase**
* **Supabase JavaScript Client**

### Development Tools

* ESLint
* PostCSS
* Autoprefixer
* Git
* GitHub

---

## 🏗️ Architecture

```text
┌──────────────────────────────┐
│          User                │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│       React Frontend         │
│                              │
│  Prompt Input                │
│  Ad Generator UI             │
│  Video Generation UI         │
│  Results / Preview           │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│       AI / Backend Layer     │
│                              │
│       Supabase               │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│        Data Storage          │
│                              │
│        Supabase DB           │
└──────────────────────────────┘
```

---

## 📂 Project Structure

```text
AI-ad-generator/
│
├── src/
│   ├── components/
│   ├── pages/
│   ├── assets/
│   ├── App.jsx
│   ├── main.jsx
│   └── ...
│
├── public/
│
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
├── vite.config.ts
├── tailwind.config.js
├── postcss.config.js
├── eslint.config.js
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/AI-ad-generator.git](https://github.com/naveenkumar50/AI-ad-generator
```

Navigate to the project:

```bash
cd AI-ad-generator
```

---

### 2. Install Dependencies

Make sure you have **Node.js** installed.

Run:

```bash
npm install
```

---

### 3. Configure Environment Variables

Create a `.env` file in the root directory:

```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Add `.env` to `.gitignore` so that sensitive credentials are not pushed to GitHub.

---

### 4. Start the Development Server

```bash
npm run dev
```

The application will be available at the local Vite development URL shown in your terminal.

---

## 📦 Available Scripts

### Development

```bash
npm run dev
```

Starts the Vite development server.

### Production Build

```bash
npm run build
```

Creates an optimized production build.

### Preview Production Build

```bash
npm run preview
```

Runs the production build locally.

### Lint

```bash
npm run lint
```

Checks the project for ESLint issues.

---

## 🎯 How It Works

The basic workflow of the application is:

```text
User
  │
  ▼
Enter Advertisement Prompt
  │
  ▼
React Application
  │
  ▼
AI Generation Process
  │
  ▼
Generate Advertisement Content
  │
  ▼
Preview / Result
  │
  ▼
Supabase
```

Users can provide a description of the advertisement they want to create. The application processes the input and generates content through the configured AI/backend workflow.

---

## 💡 Example Prompt

Users can provide prompts such as:

```text
Create a 30-second advertisement for a premium
sports shoe designed for young athletes.
Use an energetic and modern style.
```

The application can then use the prompt as the basis for generating the advertisement experience.

---

## 🎨 UI & Design

The application uses **Tailwind CSS** to create a modern interface.

Key UI characteristics include:

* Responsive layouts
* Modern cards
* Clean typography
* Interactive buttons
* Icon-based navigation
* Responsive components
* AI-focused visual design

---

## 🔐 Environment & Security

Do **not** commit private API keys or credentials to GitHub.

Use environment variables:

```env
VITE_SUPABASE_URL=...
VITE_SUPABASE_ANON_KEY=...
```

Make sure `.env` is included in `.gitignore`.

For production, also consider:

* Supabase Row Level Security (RLS)
* Authentication
* Input validation
* API rate limiting
* Secure API key management
* User authorization
* Error handling

---

## 📈 Future Improvements

Possible enhancements for the project include:

* 🎥 Real AI video generation
* 🎙️ AI voice-over generation
* 🎵 AI-generated background music
* 🖼️ AI image generation
* 📝 AI-generated ad scripts
* 🎬 Automatic video editing
* 👤 User authentication
* 📁 User project history
* 💾 Save generated advertisements
* 📤 Export videos
* 🔗 Social media sharing
* 📊 Advertisement analytics
* 🎯 Audience targeting
* 🌎 Multiple language support
* 💳 Subscription/payment system
* 🛠️ Admin dashboard

---

## 📊 Potential Application Workflow

```text
┌─────────────────┐
│  Enter Product  │
│     Details     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter AI       │
│     Prompt      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ AI Generates    │
│ Ad Content      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Preview Ad      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Save / Export   │
└─────────────────┘
```

---

## 📚 What This Project Demonstrates

This project demonstrates practical knowledge of:

* React development
* Component-based architecture
* JavaScript / JSX
* Vite
* Tailwind CSS
* Responsive web development
* Supabase integration
* Database-backed applications
* Environment variables
* Modern frontend development
* ESLint and code quality
* Git and GitHub

---

## 🚀 Deployment

The application can be deployed using modern frontend hosting platforms such as:

* Vercel
* Netlify
* Cloudflare Pages
* GitHub Pages *(for frontend-only deployments where applicable)*

Before deployment, configure the required Supabase environment variables in the hosting platform.

---

## 👨‍💻 Author

**NAVEENKUMAR A**

GitHub: `https://github.com/naveenkumar50/AI-ad-generator`

LinkedIn: `https://www.linkedin.com/in/naveenkumar-ank/`

---

## 📄 License

This project is developed for educational, portfolio, and demonstration purposes.

---

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub.

**Create smarter ads with AI. 🤖🎬**
