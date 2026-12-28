# 🎓 ScholarGuide AI

### Your Smarter Path to Scholarship Discovery

\<p align="center">   A student-focused platform simplifying scholarship discovery, eligibility understanding, document preparation, and application tracking. \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Hackathon-HyperLearningTech-006BDF?style=for-the-badge](https://img.shields.io/badge/Hackathon-HyperLearningTech-006BDF?style=for-the-badge)" alt="HyperLearningTech"/>   \<img src="[https://img.shields.io/badge/Problem_Statement-HLT--WEB--16-0A1B49?style=for-the-badge](https://img.shields.io/badge/Problem_Statement-HLT--WEB--16-0A1B49?style=for-the-badge)" alt="Problem Statement HLT-WEB-16"/>   \<img src="[https://img.shields.io/badge/Team-AIchemist-6C63FF?style=for-the-badge](https://img.shields.io/badge/Team-AIchemist-6C63FF?style=for-the-badge)" alt="Team AIchemist"/> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Frontend-HTML%20%7C%20CSS%20%7C%20JavaScript-006BDF?style=flat-square](https://img.shields.io/badge/Frontend-HTML%20%7C%20CSS%20%7C%20JavaScript-006BDF?style=flat-square)"/>   \<img src="[https://img.shields.io/badge/Backend-Supabase-3FCF8E?style=flat-square](https://img.shields.io/badge/Backend-Supabase-3FCF8E?style=flat-square)"/>   \<img src="[https://img.shields.io/badge/Project-Hackathon%20Prototype-6C63FF?style=flat-square](https://img.shields.io/badge/Project-Hackathon%20Prototype-6C63FF?style=flat-square)"/> \</p>

---

## 🏆 Hackathon Information

| Detail               | Information                            |
| -------------------- | -------------------------------------- |
| Hackathon            | HyperLearningTech                      |
| Problem Statement ID | HLT-WEB-16                             |
| Project Name         | ScholarGuide AI                        |
| Team Name            | AIchemist                              |
| Domain               | Education Technology / Student Support |
| Project Type         | Web Application                        |

---

## 🚀 About the Project

**ScholarGuide AI** is a student-focused scholarship discovery and application preparation platform developed by Team AIchemist for the HyperLearningTech hackathon.

Students often struggle to find relevant scholarship opportunities, understand complex eligibility criteria, organize required documents, and keep track of application deadlines.

ScholarGuide AI aims to bring these essential tasks together in one convenient digital workspace.

Instead of simply displaying a list of scholarships, the platform helps students understand potential opportunities based on their personal and academic profiles and organize their next steps.

## 🎯 Problem Statement — HLT-WEB-16

Many students miss valuable scholarship opportunities because:

- Scholarship information is scattered across different websites and portals.
- Eligibility criteria can be confusing and difficult to interpret.
- Students struggle to identify opportunities relevant to their academic profiles.
- Required documents are difficult to organize and manage.
- Application deadlines and progress are easy to overlook.

**The challenge is not just finding scholarships—it's knowing which opportunities to explore and how to prepare for them.**

## 💡 Our Solution

ScholarGuide AI provides a unified student workspace that supports the scholarship discovery journey.

The platform allows students to:

- Explore scholarship opportunities through a searchable catalog.
- Create a personal and academic profile.
- Compare profile details with scholarship eligibility criteria.
- Discover a shortlist of potential matching opportunities.
- Understand eligibility matches, mismatches, and missing information.
- Save scholarships for future reference.
- Organize documents using a document checklist.
- Track application progress through a personal application tracker.

## ✨ Key Features

### 📚 Scholarship Discovery

Browse scholarship opportunities with search, filters, detailed information, and sorting options.

### 🎯 Eligibility Checker

Compare student profile details against listed scholarship criteria and understand which conditions match, mismatch, or require more information.

### 🧑‍🎓 Personalized Student Profile

Maintain academic, personal, domicile, and financial information to support profile-based opportunity matching.

### 🔍 Relevant Opportunities

View a shortlist of scholarships that pass the current eligibility matching rules.

### 📄 Document Checklist

Organize commonly required scholarship documents and manage document uploads through private storage.

### 📌 Application Tracker

Track personal application progress through statuses such as Planning, In Progress, Submitted, Under Review, Selected, and Not Selected.

### ❤️ Saved Scholarships

Bookmark interesting opportunities and revisit them whenever needed.

### 📊 Student Dashboard

Access scholarship statistics, profile completion, saved opportunities, application progress, and useful shortcuts from one workspace.

### 🌐 User Authentication

Student accounts and personalized records are managed using Supabase Authentication and database access policies.

### 🎨 Responsive Student Experience

A clean, modern white-and-blue interface designed to make scholarship discovery and student workflows easier to navigate.

---

## 🛠️ Tech Stack

| Technology                  | Purpose                              |
| --------------------------- | ------------------------------------ |
| HTML5                       | Website structure                    |
| CSS3                        | Styling, layout, responsive UI       |
| Vanilla JavaScript          | Frontend logic and interactions      |
| JavaScript ES Modules       | Modular frontend architecture        |
| Supabase Auth               | User authentication                  |
| Supabase PostgreSQL         | Database and student records         |
| PostgREST                   | Database API access                  |
| Supabase Row Level Security | User-specific data access protection |
| Supabase Storage            | Private student document storage     |
| Google Gemini Integration   | Planned AI-powered assistance        |

## 🏗️ Project Architecture

```text
ScholarGuide AI
│
├── Frontend
│   ├── HTML Pages
│   ├── CSS Stylesheets
│   └── JavaScript ES Modules
│
├── Supabase Backend
│   ├── Authentication
│   ├── PostgreSQL Database
│   ├── PostgREST API
│   ├── Row Level Security
│   └── Private Storage
│
└── AI Assistant Integration
    └── Gemini API via Supabase Edge Function
```

The current frontend communicates directly with Supabase services. Student-specific data access is designed around authenticated accounts and Row Level Security policies.

## 🧠 Eligibility Matching Logic

The current scholarship matching engine uses a **deterministic, rule-based approach**.

It evaluates available student profile information against scholarship criteria such as:

- Education level
- Annual family income
- Academic marks
- Domicile state
- Category
- Stream, where applicable

The system provides criterion-level results to help students understand their potential eligibility.

> A potential match is not an official eligibility confirmation. Students must verify the requirements through the respective scholarship's official notification.

## 🔐 Privacy & Security

The platform uses Supabase services to support secure student workflows.

- Authentication-based student accounts.
- User-specific profile access.
- PostgreSQL Row Level Security policies.
- Private document storage.
- Temporary signed URLs for document viewing.

The intention is to keep personal student records accessible only to the appropriate authenticated user.

## 🎥 Project Demo

**Project Screenshots and Demo Video:** Coming soon.

\<!-- Add your deployed website or demo video link here when available -->

## 🏆 Hackathon Participation

ScholarGuide AI was developed by **Team AIchemist** as part of **HyperLearningTech**, addressing **Problem Statement HLT-WEB-16**.

The project focuses on simplifying scholarship discovery and application preparation through a student-centered digital platform.

It demonstrates practical implementation of frontend development, backend integration, database management, authentication, user-specific data handling, and problem-solving through software.

## 🚧 Current Status

ScholarGuide AI is a working prototype demonstrating its core student workflow.

Some features and data require further development and verification.

- Scholarship catalog entries currently contain demo data and illustrative award amounts/deadlines.
- The eligibility matching engine is rule-based.
- The Gemini AI assistant integration requires Edge Function deployment.
- Official scholarship data verification and broader catalog coverage remain future improvements.

## 🔮 Future Improvements

- Verified scholarship catalog from official sources.
- Live AI-powered scholarship guidance.
- Improved multilingual support.
- Automated deadline notifications.
- More advanced eligibility recommendations.
- Expanded scholarship coverage across India.
- Better accessibility and student onboarding.
- Integration with trusted official information sources.

## 👨‍💻 Team AIchemist

**Hackathon:** HyperLearningTech
**Problem Statement:** HLT-WEB-16
**Project:** ScholarGuide AI

Building technology-driven solutions to real-world student challenges.

---

\<p align="center">
&#x20; \<b>ScholarGuide AI\</b>\<br/>
&#x20; Discover Opportunities. Understand Eligibility. Move Forward.
\</p>

\<p align="center">
&#x20; Built with 💙 by Team AIchemist
\</p>
