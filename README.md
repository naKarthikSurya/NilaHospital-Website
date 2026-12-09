# Nila Hospital - Premium Next.js Healthcare Platform

[![Vercel Deployment](https://img.shields.io/badge/Deployment-Vercel-black?logo=vercel)](https://nilahospital.com)
[![Tech Stack](https://img.shields.io/badge/Stack-Next.js%2014%20%2B%20TS%20%2B%20Tailwind-000000?logo=next.js)](package.json)
[![SEO](https://img.shields.io/badge/SEO-Optimized-green)](https://nilahospital.com/sitemap.xml)

A modern, high-performance healthcare platform for **Nila Hospital**, specializing in Obstetrics, Gynaecology, and comprehensive women's care. Migrated from a Vite SPA to **Next.js 14 App Router** for superior SEO, performance, and medical authority.

## 🏥 Hospital Overview

Located in Namakkal, Nila Hospital is a premier destination for specialized women's healthcare, led by **Dr. Nithya Subashini, MBBS, DGO**.

### Core Specializations
- **Obstetrics**: High-risk pregnancy management, normal & surgical deliveries.
- **Gynaecology**: PCOS/PCOD treatment, laparoscopic surgery, and hormonal disorders.
- **Diagnostics**: Advanced ultrasound and neonatal monitoring.

## ✨ Key Features & SEO Architecture

- **Next.js App Router**: Optimized for Fast Refresh and Server-Side Rendering (SSR).
- **Advanced SEO**: 
  - **Metadata API**: Robust server-side meta tags and dynamic OpenGraph generation.
  - **Dynamic Sitemap**: Automatically generated `sitemap.xml` for all 14+ routes.
  - **JSON-LD Schema**: Integrated `MedicalOrganization` and `Physician` structured data for enhanced rich snippets.
- **Mobile-First Experience**: Optimized navigation and touch-friendly components.
- **E-E-A-T Compliance**: Specialized Medical Schema and verified doctor profiles to establish authority.

## 🚀 Technology Stack

- **Framework**: [Next.js 14](https://nextjs.org/) (App Router)
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **Styling**: [Tailwind CSS v3.4](https://tailwindcss.com/)
- **UI Components**: [shadcn/ui](https://ui.shadcn.com/) based on Radix UI
- **Icons**: [Lucide React](https://lucide.dev/)
- **Analytics**: Google tag via Google Tag Manager (`GTM-5ZXJBZWL`) + Google Analytics 4 (`G-EW038SY2B8`), configured in `app/layout.tsx` and `components/GoogleAnalytics.tsx`. Microsoft Clarity (`zqb2mzc44r`) for session recordings/heatmaps. Override with `NEXT_PUBLIC_GTM_ID` / `NEXT_PUBLIC_GA_ID` / `NEXT_PUBLIC_CLARITY_ID`.

## 🎨 Design System

- **Brand Colors**: Professional Medical Navy (`nila-navy`) and Warm Accent (`nila-warm`).
- **Typography**: Modern, readable sans-serif hierarchy (Inter/Playfair Display).
- **Assets**: Optimized SVG assets for high-density displays.

## 💻 Development

### Prerequisites:
- [Node.js](https://nodejs.org/) (v18+)
- [npm](https://www.npmjs.com/)

### Getting Started

1. **Clone & Install**
   ```bash
   git clone https://github.com/naKarthikSurya/NilaHospital-Website.git
   cd NilaHospital-Website
   npm install
   ```

2. **Run Dev Server**
   ```bash
   npm run dev
   ```

3. **Production Build**
   ```bash
   npm run build
   ```

## 🌐 Deployment

The project is optimized for deployment on **Vercel**. 

- Production: [nilahospital.com](https://nilahospital.com)
- Automatic CI/CD via GitHub Integration.

---
© 2026 Nila Hospital. All rights reserved.
