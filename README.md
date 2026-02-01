<div align="center">

# 🎓 SRM Virtual Lab - Online Learning Platform

### *Empowering Students & Educators with Comprehensive Testing & Learning Solutions*

[![React](https://img.shields.io/badge/React-18.3.1-61DAFB?style=for-the-badge&logo=react&logoColor=white)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.5.3-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6.2.6-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4.1-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Supabase](https://img.shields.io/badge/Supabase-2.39.7-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)

[🌟 Features](#-features) • [🚀 Quick Start](#-quick-start) • [📚 Documentation](#-documentation) • [🤝 Contributing](#-contributing)

---

</div>

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Deployment](#-deployment)
- [User Roles](#-user-roles)
- [Key Modules](#-key-modules)
- [Security Features](#-security-features)
- [Performance Optimization](#-performance-optimization)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🌟 Overview

**SRM Virtual Lab** is a comprehensive online learning and assessment platform designed to revolutionize education for competitive exam preparation (GATE, JEE) and academic excellence. Built with modern web technologies, it provides a seamless experience for both students and educators.

### 💡 Why SRM Virtual Lab?

- 🎯 **Targeted Preparation**: Specialized modules for GATE, JEE, and academic assessments
- 📊 **Real-time Analytics**: Track progress with detailed performance dashboards
- 🔒 **Enterprise Security**: Advanced security features including ad-blocker detection and monitoring
- 🎨 **Modern UI/UX**: Beautiful, responsive interface with smooth animations
- ⚡ **Lightning Fast**: Optimized performance with Vite and React 18
- 📱 **Mobile Responsive**: Works seamlessly across all devices

---

## ✨ Features

### 🎓 For Students

- **📝 Interactive Testing**
  - JEE-style test interface with real-time countdown
  - GATE preparation with subject-wise modules
  - Academic tests with instant results
  - Previous Year Questions (PYQ) practice

- **📚 Learning Resources**
  - Access to study materials and course content
  - Video tutorials and lectures
  - Assignment submission and tracking
  - Performance analytics and progress tracking

- **💼 Career Tools**
  - Resume builder with professional templates
  - Placement preparation resources
  - Interview question banks
  - Performance tracking dashboard

### 👨‍🏫 For Teachers

- **📊 Test Management**
  - Create and manage tests with custom difficulty levels
  - Question bank management
  - Automated grading and evaluation
  - Detailed analytics on student performance

- **📤 Content Management**
  - Upload study materials and courses
  - Create and assign assignments
  - Upload video tutorials
  - Review and grade assignments

- **📈 Analytics & Insights**
  - Student performance tracking
  - Test analytics and statistics
  - Progress monitoring
  - Custom report generation

### 🔐 For Administrators

- **👥 User Management**
  - Role-based access control (Student, Teacher, Admin, Super Admin)
  - User verification and approval
  - Account management

- **📊 System Monitoring**
  - Performance monitoring
  - Security analytics
  - Usage statistics
  - Ad-blocker detection

---

## 🛠️ Technology Stack

### Frontend
- **React 18.3.1** - UI Framework
- **TypeScript 5.5.3** - Type Safety
- **Vite 6.2.6** - Build Tool & Dev Server
- **Tailwind CSS 3.4.1** - Styling Framework
- **Framer Motion 11.0.8** - Animations
- **React Router DOM 6.22.3** - Routing

### UI Components & Libraries
- **Radix UI** - Accessible component primitives
- **Lucide React** - Beautiful icon library
- **React Type Animation** - Text animations
- **React Particles** - Interactive backgrounds

### Backend & Database
- **Supabase 2.39.7** - Backend as a Service
  - PostgreSQL Database
  - Authentication
  - Real-time subscriptions
  - Storage

### State Management & Utilities
- **Zustand 4.5.2** - State management
- **Axios 1.8.4** - HTTP client
- **date-fns 4.1.0** - Date utilities
- **clsx & tailwind-merge** - Class utilities

### PDF & Export
- **jsPDF 3.0.1** - PDF generation
- **html2canvas 1.4.1** - HTML to canvas conversion

### Development Tools
- **ESLint** - Code linting
- **PostCSS** - CSS processing
- **Autoprefixer** - CSS vendor prefixing
- **Vercel Analytics** - Performance monitoring

---

## 📁 Project Structure

```
SRM-Virtual-Lab/
├── 📂 project/                    # Main application directory
│   ├── 📂 src/
│   │   ├── 📂 components/         # Reusable UI components (26 components)
│   │   │   ├── Header.tsx
│   │   │   ├── Footer.tsx
│   │   │   ├── TeacherAssignmentUpload.tsx
│   │   │   ├── StudentAssignmentView.tsx
│   │   │   └── ...
│   │   ├── 📂 pages/              # Application pages (45+ pages)
│   │   │   ├── Home.tsx
│   │   │   ├── Login.tsx
│   │   │   ├── StudentDashboard/
│   │   │   ├── TeacherDashboard/
│   │   │   ├── TestManagement/
│   │   │   └── ...
│   │   ├── 📂 services/           # Business logic & API calls
│   │   │   ├── monitoringService.ts
│   │   │   ├── performanceService.ts
│   │   │   ├── adBlockerService.ts
│   │   │   └── ...
│   │   ├── 📂 store/              # State management (Zustand)
│   │   │   ├── authStore.ts
│   │   │   └── ...
│   │   ├── 📂 config/             # Configuration files
│   │   │   ├── environment.ts
│   │   │   ├── security.ts
│   │   │   └── ...
│   │   ├── 📂 types/              # TypeScript type definitions
│   │   ├── 📂 utils/              # Utility functions
│   │   ├── App.tsx                # Main application component
│   │   ├── main.tsx               # Application entry point
│   │   └── index.css              # Global styles
│   ├── 📂 public/                 # Static assets
│   ├── 📂 supabase/               # Supabase configuration & migrations
│   ├── 📄 index.html              # HTML entry point
│   ├── 📄 vite.config.ts          # Vite configuration
│   ├── 📄 tailwind.config.js      # Tailwind CSS configuration
│   ├── 📄 tsconfig.json           # TypeScript configuration
│   ├── 📄 package.json            # Dependencies
│   └── 📄 .env                    # Environment variables (not in git)
├── 📄 README.md                   # Project documentation
├── 📄 .gitignore                  # Git ignore file
├── 📄 package.json                # Root package.json
└── 📄 .replit                     # Replit configuration

```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** (18.x or 20.x recommended)
- **npm** or **yarn**
- **Supabase account** (for backend services)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Shudhanshu9122/SRM-Virtual-Lab.git
   cd SRM-Virtual-Lab
   ```

2. **Navigate to the project folder**
   ```bash
   cd project
   ```

3. **Install dependencies**
   ```bash
   npm install
   ```

4. **Set up environment variables**
   
   Create a `.env` file in the `project/` directory:
   ```env
   VITE_SUPABASE_URL=your_supabase_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

5. **Run the development server**
   ```bash
   npm run dev
   ```

6. **Open your browser**
   
   Navigate to [http://localhost:5173](http://localhost:5173)

### Build for Production

```bash
npm run build
```

The production build will be output to the `dist/` folder.

---

## 🌐 Deployment

### Deploying to Vercel

Since the Vite project is inside the `project/` subfolder, configure Vercel as follows:

#### Option 1: Set Root Directory (Recommended)
1. Go to your Vercel project settings
2. Set **Root Directory** to `project`
3. Set **Build Command** to `npm run build`
4. Set **Output Directory** to `dist`

#### Option 2: Custom Build Command
If you cannot set the root directory:
- **Build Command:** `cd project && npm run build`
- **Output Directory:** `project/dist`

### Environment Variables on Vercel

Add the following environment variables in your Vercel dashboard:
- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`

---

## 👥 User Roles

The platform supports four user roles with distinct permissions:

### 🎓 Student
- Take tests and view results
- Access study materials
- Submit assignments
- Track performance
- Build resumes
- Access placement resources

### 👨‍🏫 Teacher / Academic Teacher
- Create and manage tests
- Upload study materials
- Create assignments
- Review student submissions
- View analytics and reports
- Upload video tutorials

### 🛡️ Admin
- Manage users
- Monitor system performance
- View analytics
- Approve registrations

### ⚡ Super Admin
- Full system access
- Role management
- System configuration
- Advanced security settings

---

## 🎯 Key Modules

### 1️⃣ Academic Module
- Course-based learning
- Semester-wise organization
- Assignment tracking
- Study material management

### 2️⃣ GATE Preparation Module
- Subject-wise tests
- PYQ database
- Performance tracking
- Study schedule

### 3️⃣ Placement Module
- Interview preparation
- Resume builder
- Company-wise resources
- Mock interviews

### 4️⃣ Test Engine
- JEE-style interface
- Real-time countdown
- Auto-submit functionality
- Instant results
- Detailed analytics

---

## 🔒 Security Features

- ✅ **Authentication & Authorization** - Supabase Auth with role-based access
- ✅ **Ad-blocker Detection** - Monitors and detects ad-blocking software
- ✅ **Performance Monitoring** - Real-time performance tracking
- ✅ **Security Configuration** - Custom security headers and policies
- ✅ **Data Validation** - Input sanitization and validation
- ✅ **Session Management** - Secure session handling

---

## ⚡ Performance Optimization

- 🚀 **Vite Build Tool** - Lightning-fast HMR and optimized builds
- 📦 **Code Splitting** - Dynamic imports for route-based code splitting
- 🎨 **CSS Optimization** - Tailwind CSS with PurgeCSS
- 📊 **Performance Monitoring** - Custom performance tracking service
- 🔄 **Lazy Loading** - Components and routes loaded on demand
- 💾 **State Optimization** - Efficient state management with Zustand

---

## 🎨 UI/UX Features

- 🌈 **Modern Design** - Beautiful gradient backgrounds and animations
- 📱 **Responsive Layout** - Works perfectly on mobile, tablet, and desktop
- 🎭 **Smooth Animations** - Framer Motion for fluid transitions
- 🎯 **Intuitive Navigation** - Clear routing and breadcrumbs
- 🌙 **Visual Excellence** - Particle effects and interactive elements
- ♿ **Accessibility** - ARIA labels and keyboard navigation

---

## 🧪 Testing

```bash
# Run linting
npm run lint

# Build production (to check for errors)
npm run build

# Preview production build
npm run preview
```

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Contribution Guidelines

- Follow the existing code style
- Write meaningful commit messages
- Update documentation as needed
- Test your changes thoroughly
- Ensure no lint errors

---

## 📞 Support

- 📧 **Email**: support@srmvirtuallab.com
- 💬 **Issues**: [GitHub Issues](https://github.com/Shudhanshu9122/SRM-Virtual-Lab/issues)
- 📚 **Documentation**: See `/faq`, `/support`, and `/tutorials` routes in the app

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- React Team for the amazing framework
- Supabase for the excellent backend platform
- Vercel for hosting and analytics
- All contributors and users of this platform

---

<div align="center">

### 🌟 Star this repository if you find it helpful!

Made with ❤️ by the SRM Virtual Lab Team

[![GitHub stars](https://img.shields.io/github/stars/Shudhanshu9122/SRM-Virtual-Lab?style=social)](https://github.com/Shudhanshu9122/SRM-Virtual-Lab/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/Shudhanshu9122/SRM-Virtual-Lab?style=social)](https://github.com/Shudhanshu9122/SRM-Virtual-Lab/network/members)

[⬆ Back to Top](#-srm-virtual-lab---online-learning-platform)

</div>