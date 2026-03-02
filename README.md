# SmartResume Generator

**Customized Resumes for Every Opportunity**

An AI-powered resume builder that tailors your resume to match any job description. Get ATS-optimized, professionally formatted resumes in seconds.

![SmartResume Generator](https://img.shields.io/badge/SmartResume-Generator-blue?style=for-the-badge)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=node.js)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3-38B2AC?style=flat-square&logo=tailwindcss)

---

## Features

- **AI-Powered Tailoring** — Automatically rewrites and reorders your resume to match job requirements
- **ATS Optimization** — Keywords are optimized for Applicant Tracking Systems
- **Match Score** — Instantly see how well your resume matches the job description
- **3 Professional Templates** — Professional, Modern, and Minimal designs
- **PDF Export** — Download your tailored resume as a beautifully formatted PDF
- **Smart Keyword Matching** — Built-in rule-based engine works without any API key
- **OpenAI Integration** — Optional GPT-4o-mini integration for enhanced AI tailoring
- **Save & Load** — Save your profile to browser localStorage
- **Sample Data** — One-click sample profile to try the app instantly
- **Privacy First** — Your data stays in your browser

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React 18, Vite, TailwindCSS, Lucide Icons |
| **Backend** | Node.js, Express |
| **AI Engine** | OpenAI GPT-4o-mini (optional) + Built-in smart matcher |
| **PDF Generation** | Puppeteer |
| **Routing** | React Router v6 |
| **Notifications** | React Hot Toast |

---

## Getting Started

### Prerequisites

- **Node.js** 18+ installed
- **npm** or **yarn**

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd smartresume-generator
   ```

2. **Install all dependencies**
   ```bash
   npm install
   cd client && npm install
   cd ../server && npm install
   cd ..
   ```

3. **Configure environment** (optional — for AI features)
   ```bash
   # Edit server/.env and add your OpenAI API key
   OPENAI_API_KEY=sk-your-key-here
   ```
   > The app works perfectly without an API key using the built-in smart matching engine.

4. **Start the development servers**
   ```bash
   npm run dev
   ```
   This starts both the backend (port 5000) and frontend (port 3000) concurrently.

5. **Open in browser**
   ```
   http://localhost:3000
   ```

---

## Usage

1. **Enter Your Profile** — Fill in personal info, experience, education, skills, projects, and certifications
2. **Paste Job Description** — Copy-paste the job posting you're targeting
3. **Click "Tailor Resume"** — The AI analyzes the job and customizes your resume
4. **Review & Download** — Check the match score, suggestions, preview, and download as PDF

### Quick Start
- Click **"Load Sample"** to populate with demo data
- Click **"Use Sample"** in the Job Description step for a sample job posting
- Click **"Tailor Resume"** to see the magic happen!

---

## Project Structure

```
├── client/                  # React frontend
│   ├── src/
│   │   ├── components/      # Reusable UI components
│   │   │   ├── Navbar.jsx
│   │   │   ├── Footer.jsx
│   │   │   ├── PersonalInfoForm.jsx
│   │   │   ├── ExperienceForm.jsx
│   │   │   ├── EducationForm.jsx
│   │   │   ├── SkillsForm.jsx
│   │   │   ├── ProjectsCertsForm.jsx
│   │   │   ├── JobDescriptionInput.jsx
│   │   │   ├── ResumePreview.jsx
│   │   │   └── LoadingOverlay.jsx
│   │   ├── pages/
│   │   │   ├── LandingPage.jsx
│   │   │   └── BuilderPage.jsx
│   │   ├── services/
│   │   │   └── api.js       # API client
│   │   ├── utils/
│   │   │   └── resumeData.js # Data structures & samples
│   │   ├── styles/
│   │   │   └── index.css     # Tailwind + custom styles
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── index.html
│
├── server/                   # Express backend
│   ├── routes/
│   │   └── resume.js         # API endpoints
│   ├── services/
│   │   ├── aiService.js      # AI tailoring engine
│   │   └── pdfService.js     # PDF generation
│   ├── utils/
│   │   └── templateEngine.js # Resume HTML templates
│   ├── index.js              # Server entry point
│   └── .env                  # Environment variables
│
├── package.json              # Root package with dev scripts
└── README.md
```

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/resume/tailor` | Tailor a resume to a job description |
| `POST` | `/api/resume/preview` | Get HTML preview of resume |
| `POST` | `/api/resume/generate-pdf` | Generate and download PDF |
| `GET` | `/api/health` | Health check |

---

## Resume Templates

| Template | Style | Best For |
|----------|-------|----------|
| **Professional** | Clean single-column with blue accents | Corporate, finance, consulting |
| **Modern** | Two-column sidebar with gradient | Tech, design, startups |
| **Minimal** | Elegant serif typography | Academia, writing, executive |

---

## Configuration

### OpenAI Integration (Optional)

For enhanced AI-powered tailoring, add your OpenAI API key to `server/.env`:

```env
OPENAI_API_KEY=sk-your-key-here
```

Without an API key, the app uses a sophisticated built-in smart matcher that:
- Extracts keywords from job descriptions
- Scores and reorders your skills by relevance
- Prioritizes matching experience bullet points
- Calculates a job match score
- Generates improvement suggestions

---

## License

MIT License — feel free to use, modify, and distribute.

---

**SmartResume Generator** — *Your resume, perfected for every opportunity.*
