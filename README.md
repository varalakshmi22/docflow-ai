# DocFlow AI 🚀

[![Next.js](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-38B2AC?style=for-the-badge&logo=tailwind-css)](https://tailwindcss.com/)
[![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748?style=for-the-badge&logo=prisma)](https://www.prisma.io/)

An AI-powered, enterprise-grade document approval workflow platform. Built to streamline document reviews, detect grammar/compliance issues via AI, and route files through secure, role-based approval workflows.

## 💡 About the Project

Teams often manage document reviews through fragmented email chains, shared folders, and spreadsheets. This leads to poor visibility, missing audit trails, and slow approvals. 

**DocFlow AI** solves this by providing a centralized, secure SaaS platform where users can:
1. Upload documents (PDF, DOCX, TXT).
2. Instantly analyze them using AI for grammar checks, summaries, and improvement suggestions.
3. Route documents through configurable, role-based approval workflows (e.g., Reviewer → Manager → Admin).
4. Track real-time status and maintain a full audit trail.

*This project is built to showcase modern, enterprise-ready Next.js patterns, translating 4+ years of React enterprise workflow experience into the Next.js App Router ecosystem.*

## ✨ Core Features

- 🔐 **Secure Authentication:** Custom JWT implementation with HTTP-only, SameSite cookies enforced via Next.js Edge Middleware.
- 🤖 **AI Document Analysis:** Integration with Groq/OpenAI to extract text, summarize, and flag grammar/compliance issues before final submission.
- 📊 **Configuration-Driven Tables:** High-performance, sortable, and filterable data tables driven by URL search parameters (no heavy client-side state).
- 🚀 **Performance Optimized:** React Server Components (RSC) for data fetching, `<Suspense>` streaming for UI responsiveness, and `next/dynamic` for lazy-loading heavy components.
- 🎨 **Modern UI:** Built with Tailwind CSS and `shadcn/ui` for a clean, accessible, and customizable enterprise design system.

## 🛠️ Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Framework** | Next.js 15 (App Router), React 18 |
| **Language** | TypeScript (Strict Mode) |
| **Styling** | Tailwind CSS, `shadcn/ui`, Lucide Icons |
| **Database** | PostgreSQL, Prisma ORM |
| **Authentication** | `jose` (JWT), Next.js Middleware, HTTP-only Cookies |
| **Validation** | Zod, React Hook Form |
| **AI & Storage** | Groq API (LLM), Uploadthing / Supabase Storage |
| **Deployment** | Vercel |

## 📂 Project Structure

The project uses a **feature-driven** folder structure for scalability:

```text
src/
├── app/                    # Next.js App Router (Routes & Layouts)
│   ├── (auth)/             # Route group: Login/Register
│   ├── (dashboard)/        # Route group: Protected app
│   ├── api/                # API Routes (Webhooks, external integrations)
│   └── layout.tsx          # Root layout
├── components/             # Reusable UI (shadcn/ui & custom layouts)
├── features/               # Domain-specific logic (auth, documents, workflows)
│   ├── components/         # Feature-specific UI
│   ├── actions/            # Server Actions for mutations
│   └── schemas/            # Zod validation schemas
├── lib/                    # Core utilities (db, auth, ai, storage, utils)
├── hooks/                  # Client-side custom hooks
└── types/                  # Global TypeScript interfaces