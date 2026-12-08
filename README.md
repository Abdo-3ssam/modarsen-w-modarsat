# 🎓 مدرسين ومدرسات | Modarsen & Modarsat

### Connecting Students with the Right Teachers

<p align="center">
  <strong>A Modern Educational Platform for Students, Parents, and Teachers</strong>
</p>

<p align="center">
  <a href="https://abdo-3ssam.github.io/modarsen-w-modarsat/">🌐 Live Website</a> •
  <a href="https://github.com/Abdo-3ssam/modarsen-w-modarsat">💻 GitHub Repository</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Education-blue?style=for-the-badge" alt="Education Platform">
  <img src="https://img.shields.io/badge/Language-Arabic-green?style=for-the-badge" alt="Arabic">
  <img src="https://img.shields.io/badge/Deployment-GitHub%20Pages-black?style=for-the-badge&logo=github" alt="GitHub Pages">
  <img src="https://img.shields.io/badge/Database-Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase">
</p>

---

## 📖 About the Project

**Modarsen & Modarsat (مدرسين ومدرسات)** is an educational platform designed to connect students and parents with qualified male and female teachers across different academic subjects and educational stages.

The platform focuses on the Saudi and Gulf educational markets, providing an accessible online learning experience that helps students find suitable teachers and access educational resources.

Our goal is to make learning more accessible, organized, and effective by bringing students, parents, and educators together in one educational environment.

### 🎯 Our Mission

To simplify the process of finding qualified teachers, support students throughout their educational journey, and create new opportunities for educators to share their knowledge and experience.

---

## ✨ Key Features

### 👨‍🎓 For Students & Parents
- Explore educational services and available courses.
- Discover teachers and their educational profiles.
- Browse educational subjects and learning resources.
- Access information about different educational stages.
- Read educational articles and helpful learning tips.
- Contact the platform for inquiries and assistance.

### 👩‍🏫 For Teachers
- A platform designed to introduce teachers and their expertise.
- Educational profiles and instructor information.
- Opportunities to present teaching services and academic subjects.
- A professional online presence for educators.

### 📰 Educational Blog
- Dynamic article management powered by Supabase.
- Publish and manage educational articles.
- Store and display article images.
- Access educational content through the website.
- Support for continuously updating educational resources.

### 🔐 Admin Dashboard
- Secure administrator authentication.
- Role-based access control.
- Create, edit, and delete blog articles.
- Upload and manage article images.
- Store articles and related data in Supabase.
- Multiple administrator accounts with independent access permissions.

### 📱 User Experience
- Responsive website layout.
- Arabic Right-to-Left (RTL) interface.
- Organized navigation and clean page structure.
- User-friendly design across desktop, tablet, and mobile devices.

---

## 🛠️ Technologies Used

The project is built using modern web technologies and cloud-based services.

| Technology | Purpose |
|---|---|
| HTML5 | Website structure and content |
| CSS3 | Styling and responsive layouts |
| JavaScript | Interactive functionality |
| Bootstrap | Responsive UI components |
| Font Awesome | Icons and visual elements |
| Supabase | Database, authentication, and storage |
| PostgreSQL | Database engine behind Supabase |
| Git & GitHub | Version control and source management |
| GitHub Pages | Website hosting and deployment |

---

## 🏗️ Project Architecture

The platform uses a lightweight frontend architecture with Supabase providing backend services.

```text
                  ┌──────────────────────┐
                  │       Visitors       │
                  │  Students & Parents  │
                  └──────────┬───────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │     Website UI       │
                  │    HTML / CSS / JS   │
                  └──────────┬───────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │       Supabase       │
                  ├──────────────────────┤
                  │  PostgreSQL Database │
                  │  Authentication      │
                  │  Storage             │
                  │  Row Level Security  │
                  └──────────────────────┘

                  ┌──────────────────────┐
                  │     GitHub Pages     │
                  │   Website Hosting    │
                  └──────────────────────┘
```

---

## 📂 Project Structure

```text
modarsen-w-modarsat/
│
├── index.html
│
├── about.html
├── blog.html
├── contact.html
├── course.html
├── course-details.html
├── instructor.html
├── pricing.html
│
├── assets/
│   ├── css/
│   ├── js/
│   ├── images/
│   └── fonts/
│
├── README.md
│
└── ...
```

*The structure above represents the main website files and asset directories. Additional pages and resources may exist in the repository.*

---

## 🚀 Getting Started

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Abdo-3ssam/modarsen-w-modarsat.git
```

### 2. Navigate to the Project Directory

```bash
cd modarsen-w-modarsat
```

### 3. Open the Website

Open `index.html` in your browser.

For a better development experience, you can use the **Live Server** extension in Visual Studio Code.

---

## 🔌 Supabase Configuration

The project uses Supabase for database operations, administrator authentication, and image storage.

To configure your own Supabase project:

1. Create a project on [Supabase](https://supabase.com/).
2. Configure the required database tables.
3. Set up the authentication system.
4. Configure the required Storage bucket.
5. Apply appropriate Row Level Security (RLS) policies.
6. Configure administrator roles and permissions.

### Environment Configuration

The frontend uses the Supabase JavaScript client.

```javascript
const SUPABASE_URL = "YOUR_SUPABASE_PROJECT_URL";

const SUPABASE_ANON_KEY = "YOUR_SUPABASE_PUBLISHABLE_KEY";

const db = window.supabase.createClient(
    SUPABASE_URL,
    SUPABASE_ANON_KEY
);
```

**Security Notes:**

- Never expose your Supabase `service_role` key in frontend code.
- Use the publishable/anon key for public client-side access.
- Enable Row Level Security (RLS) on database tables.
- Restrict administrative operations to authorized users.
- Validate permissions on the database side, not only in JavaScript.

---

## 🔒 Security & Access Control

Security is an important part of the platform's administrative functionality.

The project uses:

- Supabase Authentication for administrator login.
- Role-based authorization for administrative accounts.
- PostgreSQL Row Level Security (RLS).
- Database-side role verification.
- Controlled access to article management operations.
- Supabase Storage policies for uploaded images.

These mechanisms help protect administrative operations and prevent unauthorized modifications.

---

## 🌍 Deployment

The website is deployed using **GitHub Pages**, providing static website hosting directly from the GitHub repository.

### Live Website

🌐 https://abdo-3ssam.github.io/modarsen-w-modarsat/

### Deployment Workflow

The project is maintained through Git and GitHub.

```bash
git add .

git commit -m "Update website"

git push origin main
```

After pushing changes to the configured GitHub Pages branch, the website is updated through the GitHub Pages deployment process.

---

## 🔎 SEO & Search Engine Optimization

The platform aims to improve its visibility in search engines and reach students and parents searching for educational services.

SEO considerations include:

- Search-friendly page titles and descriptions.
- Semantic HTML structure.
- Mobile-friendly layouts.
- Descriptive image alternative text.
- XML Sitemap.
- Robots.txt configuration.
- Google Search Console integration.
- Custom domain support.

Target search topics include:

- مدرسين ومدرسات
- مدرسين ومدرسات السعودية
- مدرسين أونلاين
- مدرس رياضيات في السعودية
- مدرسين للمناهج السعودية

---

## 🎯 Project Vision

We believe that quality education starts with connecting students to the right teachers.

**مدرسين ومدرسات** aims to grow into a comprehensive educational platform that supports students, empowers teachers, and makes online learning easier and more accessible across Saudi Arabia and the Gulf region.

Our vision is to build a trusted educational community where knowledge connects people and creates better learning opportunities.

---

## 👨‍💻 Developer

**Abdelrahman Essam Mohamed**

Computer Science Graduate | Web Developer | Educational Platform Creator

- GitHub: [@Abdo-3ssam](https://github.com/Abdo-3ssam)
- LinkedIn: [Abdelrahman Essam](https://www.linkedin.com/in/abdo-essam-70a15132a/)
- Email: abdoe4126@gmail.com

---

## 📄 License

This project is developed for the **مدرسين ومدرسات** educational platform.

All rights reserved unless otherwise specified.

---

<p align="center">
  <strong>مدرسين ومدرسات</strong>
  <br>
  <em>Connecting Knowledge. Empowering Education. Building Futures.</em>
  <br><br>
  Made with ❤️ for Education
</p>
