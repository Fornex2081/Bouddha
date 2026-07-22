# Bouddha International School - Frontend Developer Guide

Welcome to the comprehensive developer guide for the Bouddha International School frontend project. This documentation is written to help new and existing developers quickly adapt to the project's codebase, architecture, database schemas, utility systems, and directory layout.

---

## 1. Project Architecture & Tech Stack

This application is built on Next.js 15 using the App Router architecture, coupled with TypeScript for static type safety. The interface is styled using Tailwind CSS and animated using Framer Motion. 

### Core Tech Stack Summary
*   **Framework**: [Next.js 15 (App Router)](https://nextjs.org/) using TypeScript.
*   **Styling**: [Tailwind CSS](https://tailwindcss.com/) with a custom design palette.
*   **State & Animation**: [Framer Motion](https://www.framer.com/motion/) for fluid animations, entry fades, and micro-interactions.
*   **Database**: [Prisma ORM](https://www.prisma.io/) connecting to a PostgreSQL instance.
*   **Background Jobs**: [pg-boss](https://github.com/timgit/pg-boss) for managing asynchronous queue actions.
*   **Email & PDF Generation**: [Nodemailer](https://nodemailer.com/) and [pdf-lib](https://pdf-lib.js.org/) for building and sending registration forms.
*   **Interactive Maps**: [Leaflet](https://leafletjs.org/) with `react-leaflet` to manage pick-up address geocoding and placement.
*   **CMS API Source**: Dynamic marketing content blocks fetched from a headless [Strapi CMS](https://strapi.io/) instance.

---

## 2. Global Directory Map

The root project is structured as follows:

*   [app/](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app) - App Router pages, static/dynamic layouts, and REST API endpoints.
*   [components/](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components) - Reusable components grouped by UI elements, CMS layout blocks, and multi-step inputs.
*   [data/](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/data) - Core datasets such as Nepal provinces, districts, and municipalities.
*   [lib/](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/lib) - Shared database clients, API wrappers, authentication rulesets, and security middlewares.
*   [prisma/](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/prisma) - Database models, migration tracking folders, and client declarations.
*   [public/](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/public) - High-resolution assets, icons, fonts, and localized SVG icons.
*   [scripts/](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/scripts) - Automated calendar migration utilities.
*   [basvuruTamamlamaAnimasyon/](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/basvuruTamamlamaAnimasyon) - A standalone Vite-based playground for prototyping submission page animations (excluded from the Next.js production builds).

---

## 3. Comprehensive File-by-File Guide

### 📂 [app/](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app) (Routes & API Controllers)

The Next.js `app` folder controls page routing, global styling variables, and REST endpoints.

#### Root Configuration Files:
*   [layout.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/layout.tsx): Wraps the entire application. Loads custom fonts (Lexend, Geist Mono), hooks the global styling, and sets up common context wrappers like `NextAuthProvider` and layout templates.
*   [page.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/page.tsx): Main homepage layout. Queries home content blocks from Strapi CMS and passes the blocks list to [BlockRenderer](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/BlockRenderer.tsx).
*   [globals.css](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/globals.css): Declares tailwind modules, typography extensions, custom scrollbar overrides, and core theme colors.
*   [not-found.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/not-found.tsx): Dynamic 404 page rendering custom canvas gradient backgrounds ([Grainient](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/Grainient.tsx)) and an interactive retro game to engage users who hit missing links.
*   [not-found.css](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/not-found.css): Style sheet containing animation rules and layouts for the 404 game structure.

#### Route Pages:
*   **`[slug]/`**
    *   [page.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/%5Bslug%5D/page.tsx): Catch-all dynamic page template. Resolves URLs directly against the CMS. Queries the page metadata and block hierarchies, printing them sequentially.
*   **`academic-calendar/`**
    *   [page.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/academic-calendar/page.tsx): Renders the school's calendar interface. Pulls academic events from the CMS, enabling users to filter events by category or view monthly grids.
*   **`admin/appointments/`**
    *   [page.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/admin/appointments/page.tsx): Parent interview admin dashboard. Displays upcoming appointment schedules, customer details, and allows administrators to modify session statuses.
*   **`application-process/`**
    *   `admission-form/`
        *   [page.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/application-process/admission-form/page.tsx): Container page for the multi-step online student registration. Coordinates form step tracking, holds intermediate datasets, and mounts target steps.
    *   `book-interview/`
        *   [page.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/application-process/book-interview/page.tsx): Landing page for scheduling principal/admission interviews. Hosts instructions and handles Calendly-style booking slots.
*   **`career/`**
    *   [page.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/career/page.tsx): Core careers section landing page. Introduces school history, core benefits, culture highlights, and hosts grid listings of job categories.
    *   `jobs/`
        *   [page.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/career/jobs/page.tsx): Paginated job opportunities feed. Integrates with the backend search filters (department, category) to load active listings.
        *   `[slug]/`
            *   [page.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/career/jobs/%5Bslug%5D/page.tsx): Individual position overview page. Evaluates job descriptions, duties, criteria, and renders the job application upload portal.
*   **`contact/`**
    *   [page.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/contact/page.tsx): Visual contact center. Displays campus coordinates on a leaflet map, addresses, phone contacts, and provides general-purpose message inputs.
*   **`eca-and-block-incharges/`**
    *   [page.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/eca-and-block-incharges/page.tsx): Layout detailing extracurricular activity structures and listing respective staff block coordinators.
*   **`events/`**
    *   [page.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/events/page.tsx): General-purpose gallery of past school functions, ceremonies, and workshops.
*   **`hod/`**
    *   [page.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/hod/page.tsx): Head of Department (HOD) page. Retrieves HOD bios, fields of specialization, and academic credentials from the Strapi API.
*   **`login/`**
    *   [page.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/login/page.tsx): Authentication entrance wrapper. Features tab systems dividing parent, teacher, and student authentication portals.
*   **`management/`**
    *   [page.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/management/page.tsx): Management committee bio page, utilizing layout components and 3D carousels to render details of school trustees.
*   **`news/`**
    *   [page.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/news/page.tsx): Categorized school news repository. Features search bars, tag-based navigation filters, and date-range sorters.
    *   `[slug]/`
        *   [page.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/news/%5Bslug%5D/page.tsx): Deep article viewer. Renders dynamic CMS paragraphs, rich media slideshows, and suggests other articles under the same category.
*   **`school-uniform/`**
    *   [page.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/school-uniform/page.tsx): Details uniforms required for pre-school, middle-school, and higher-secondary blocks. Displays uniform configurations in an infinite loop marquee.

#### API Controllers (`app/api/`):
*   **`appointments/available-slots/route.ts`**
    *   [route.ts](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/api/appointments/available-slots/route.ts): Evaluates slot calendars. Reads custom service types and durations, checks existing database reservations, maps active availability rules, and generates array blocks of valid timestamps.
*   **`appointments/create/route.ts`**
    *   [route.ts](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/api/appointments/create/route.ts): Handles transaction safety during interview bookings. Runs rate validation, verifies availability boundaries, locks the slot, creates the booking record, and enqueues confirmation notification jobs.
*   **`appointments/guest-user/route.ts`**
    *   [route.ts](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/api/appointments/guest-user/route.ts): Generates or finds basic guest accounts using parents' email addresses. Integrates authentication bypass limits for parents booking slots.
*   **`appointments/seed/route.ts`**
    *   [route.ts](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/api/appointments/seed/route.ts): Development tool endpoint. Resets and inserts default service rows (e.g. Admission Tour) and test provider profiles.
*   **`appointments/services-list/route.ts`**
    *   [route.ts](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/api/appointments/services-list/route.ts): Queries and returns active service types, details, and duration configs.
*   **`auth/[...nextauth]/`**
    *   [route.ts](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/api/auth/%5B...nextauth%5D/route.ts): Implements credentials flow callbacks, password checking mechanisms, and maps profile parameters to access JWTs.
*   **`send-email/`**
    *   [route.ts](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/app/api/send-email/route.ts): Main form ingestion engine. Validates request origins, parses multi-part uploads, paints enrollment details and the student photo onto a canvas to build an A4 enrollment PDF, and dispatches the files using SMTP.

---

### 📂 [components/](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components) (Modular Frontend Layouts)

#### 📂 [forms/](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/forms) (Input and Validation Modules)
*   [StudentRegistrationForm.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/forms/StudentRegistrationForm.tsx): Step-by-step registration coordinator. Manages inputs across multiple steps (Student Information, Sibling History, Medical Details, Transport, and Form Signatures).
*   [TransportationForm.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/forms/TransportationForm.tsx): Geolocation configuration. Feeds district/municipality selectors, captures bus-route values, and references location pin coordinate changes.
*   [LocationMap.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/forms/LocationMap.tsx): Custom OpenStreetMap coordinate picker using `react-leaflet`. Automatically positions markers and outputs latitude/longitude values to parent components.
*   [ParentsAcknowledgementForm.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/forms/ParentsAcknowledgementForm.tsx): Checklist statement representing rules, curricula agreements, and verification guidelines.
*   [AppointmentBookingForm.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/forms/AppointmentBookingForm.tsx): Calendar interface that lists available slots, dynamically queries dates, and submits booking payloads.
*   [JobApplicationForm.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/forms/JobApplicationForm.tsx): Standardized application form for open positions. Handles applicant names, credentials, cover letters, and handles CV uploads.
*   [FileUploadArea.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/forms/FileUploadArea.tsx): Drag-and-drop file uploader supporting size validation, formats filtering (PDF, PNG, JPG), and interactive drop zones.

#### 📂 [ui/](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/ui) (Overlay Panels)
*   [ConfirmModal.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/ui/ConfirmModal.tsx): Reusable modal overlay requesting confirmation before irreversible edits or resets.
*   [SubmissionProgressModal.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/ui/SubmissionProgressModal.tsx): Live progress tracking dashboard. Animates transitions as files upload, database entities compile, and confirmations dispatch.

#### Reusable Layout Blocks:
*   [BlockRenderer.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/BlockRenderer.tsx): CMS block router. Iterates over JSON arrays from the database and maps them to respective component views.
*   [Navbar.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/Navbar.tsx): Main navigation header. Features delayed-hover menus, layout overrides, responsive hamburger menus, and mega-menus.
*   [Footer.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/Footer.tsx): Application footer. Lists address coordinates, legal disclaimers, maps, social badges, and quick links.
*   [Grainient.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/Grainient.tsx): High-performance canvas-based WebGL background shader that animates gradient blends.
*   [Hero.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/Hero.tsx): Centered banner element presenting main page headings, subtext, and custom actions.
*   [HeroSlider.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/HeroSlider.tsx): Main landing page slider built using Swiper. Displays rich imagery and animated headings using Framer Motion.
*   [PageHero.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/PageHero.tsx): Banner block displaying category titles, descriptions, and path indicators at the top of interior routes.
*   [PageHeader.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/PageHeader.tsx): Stylized top title wrapper used for layout formatting.
*   [SectionHeader.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/SectionHeader.tsx): Custom title component with geometric indicators.
*   [StatsBlock.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/StatsBlock.tsx): Grid showing key metrics (e.g. total students, active clubs, history). Counts up when scrolled into view.
*   [CountUpNumber.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/CountUpNumber.tsx): Controls numbers increment logic.
*   [InteractiveCalendar.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/InteractiveCalendar.tsx): Double-column calendar containing monthly planners and chronological list views of upcoming events.
*   [TeamCarousel.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/TeamCarousel.tsx): 3D profile swiper highlighting board members.
*   [TeamMemberCard.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/TeamMemberCard.tsx): Profile layout block displaying teacher bios, social profiles, and photos.
*   [ProductMarquee.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/ProductMarquee.tsx): Horizontal marquee displaying uniform details.
*   [SlidingLogoMarquee.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/SlidingLogoMarquee.tsx): Moving ticker showing partner logo badges.
*   [VideoCardsBlock.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/VideoCardsBlock.tsx): Cards displaying YouTube clips. Launches overlay players when clicked.
*   [VideoHero.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/VideoHero.tsx): Background video component that plays campus footage.
*   [RelatedPages.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/RelatedPages.tsx): Swiper sidebar showcasing sibling routes under the active category.
*   [RichEditor.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/RichEditor.tsx): Renders custom CMS rich editor blocks (lists, italic formatting, bold quotes, headings).
*   [ScrollReveal.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/ScrollReveal.tsx): Framer Motion helper wrapping content to animate layout reveals when they enter the viewport.
*   [TabbedContent.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/TabbedContent.tsx): Content tabs that switch between curriculum tables or requirements.
*   [ApplicationTable.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/ApplicationTable.tsx): Responsive grid showing admissions prerequisites and steps.
*   [FeatureGrid.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/FeatureGrid.tsx): Layout showcasing amenities, transportation details, or club parameters.
*   [ImageAndText.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/ImageAndText.tsx): Layout showing details in alternating rows, placing photos next to descriptive copy.
*   [ImageGrid.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/ImageGrid.tsx): Fixed gallery displaying campus photos.
*   [ImageSlider.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/ImageSlider.tsx): Responsive sliding image gallery.
*   [SingleImage.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/SingleImage.tsx): Displays a standalone image.
*   [CallToAction.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/CallToAction.tsx): Attention-grabbing component prompting actions (e.g. "Apply Now").
*   [FloatingCTA.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/FloatingCTA.tsx): Floating widget hovering at screen margins for fast access to enrollments or help.
*   [LayoutWrapper.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/LayoutWrapper.tsx): Controls structural container widths.
*   [NewsCarousel.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/NewsCarousel.tsx): Carousel displaying news headlines and tags.
*   [NewsFeed.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/NewsFeed.tsx): Layout rendering chronological news feeds.
*   [NewsFilters.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/NewsFilters.tsx): Sidebar containing buttons to filter posts.
*   [NewsGrid.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/NewsGrid.tsx): Responsive news list.
*   [OurValues.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/OurValues.tsx): Accordion card deck highlighting values (e.g. integrity, discipline, respect).
*   [Pagination.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/Pagination.tsx): Core controls to navigate multi-page lists.
*   [QuoteBlock.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/QuoteBlock.tsx): Renders styling for testimonial highlights.
*   [RecentArticles.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/RecentArticles.tsx): Sidebar showing recent publications.
*   [SharedSection.tsx](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/components/SharedSection.tsx): A shared section layout helper.

---

### 📂 [lib/](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/lib) (Helper Utilities)

*   [authOptions.ts](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/lib/authOptions.ts): Configures NextAuth credential handlers, session token mapping, login rules, and redirects.
*   [menuMeta.ts](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/lib/menuMeta.ts): Shared menu lookup dictionary. Contains icons and short descriptions for each menu item label.
*   [prisma.ts](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/lib/prisma.ts): Prevents connection leaks in development. Implements a global database client singleton.
*   [queue.ts](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/lib/queue.ts): Configures `pg-boss` (PostgreSQL job queue helper). Used to queue emails and manage delayed notification reminders.
*   [security.ts](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/lib/security.ts): Security filters. Includes IP-based rate-limiting and origin checks to protect API routes.
*   [strapi.ts](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/lib/strapi.ts): Normalizes API fetch structures, mapping media paths and translating Strapi v4 vs v5 data envelopes.
*   [global/strapi.ts](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/lib/global/strapi.ts): Fallback, client-safe Strapi utilities.
*   [utils.ts](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/lib/utils.ts): Custom helper linking `clsx` and `tailwind-merge` outputs (`cn(...)`).

---

### 📂 [data/](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/data) (Location Presets)

*   [nepalLocations.ts](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/data/nepalLocations.ts): Geolocation hierarchy. Exposes Nepal's provinces, districts, and municipalities for cascading forms.

---

### 📂 [prisma/](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/prisma) (Database Schema)

*   [schema.prisma](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/prisma/schema.prisma): Stores configuration settings, models, relations, indexes, and schemas.

#### Schema Table / Model Definitions:
1.  **`User`**: Account identity records. Supports role parameters (customer, provider, admin), login credentials, and coordinates parent bookings.
2.  **`ProviderProfile`**: Staff details. Defines specific duration parameters, active status toggles, and schedule buffer times.
3.  **`Service`**: Available appointment services (e.g. Principal Interview, Admission Tour) and their duration values.
4.  **`Availability`**: Time block matrices. Can target specific weekly days (0 = Sunday, 6 = Saturday) or lock custom override days (e.g. holidays).
5.  **`Appointment`**: Connects a Customer, Provider, and Service. Logs session starts/ends in UTC, tracks payment statuses, and registers cancellations.
6.  **`Notification`**: Queue logger tracking scheduled reminders and confirmations.

---

### 📂 [scripts/](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/scripts) (Calendar Operations)

*   [import-calendar.js](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/scripts/import-calendar.js): Maintenance utility script. Automatically clears existing events from the Strapi CMS and bulk-populates new school events.

---

## 4. Key Configurations & Environment Variables

### Root Configurations:
*   [package.json](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/package.json): Lists production dependencies (like Framer Motion, Leaflet, Prisma, pg-boss, pdf-lib, Swiper) and build script targets.
*   [next.config.ts](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/next.config.ts): Next.js configuration. Disables image optimization globally to handle local assets without DNS resolution errors, and configures remote patterns for CMS assets.
*   [tailwind.config.ts](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/tailwind.config.ts): Tailwind config. Implements custom theme colors, extends font families (Lexend), and defines animations.
*   [tsconfig.json](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/tsconfig.json): TypeScript parameters, module resolution setups, path aliases, and build boundary parameters.
*   [prisma.config.ts](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/prisma.config.ts): Prisma configuration pointing to schema directories and local migration locations.
*   [eslint.config.mjs](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/eslint.config.mjs): Coding standards config.
*   [postcss.config.mjs](file:///e:/Kolej%20site%20proje/kurumsal-kolej-projesi/frontend/postcss.config.mjs): PostCSS processing settings.

### Required Environment Settings (`.env.local` / `.env`):
For the application to function correctly, create a `.env.local` file containing the following variables:

```ini
# PostgreSQL Connection URL
DATABASE_URL="postgresql://username:password@localhost:5432/school_db?schema=public"

# NextAuth Access Parameters
NEXTAUTH_SECRET="your-jwt-signing-secret-key-phrase"
NEXTAUTH_URL="http://localhost:3000"

# Strapi Headless CMS URL
NEXT_PUBLIC_STRAPI_API_URL="http://127.0.0.1:1337"

# Public Site URL Reference
NEXT_PUBLIC_SITE_URL="http://localhost:3000"

# Nodemailer SMTP Configuration
EMAIL_HOST="smtp.example.com"
EMAIL_PORT=587
EMAIL_USER="your-smtp-username"
EMAIL_PASS="your-smtp-password"
```

---

## 5. Standard Development Commands

Use the following commands from the project root:

```bash
# 1. Install required packages
npm install

# 2. Start local Next.js development server
npm run dev

# 3. Synchronize database client types with Prisma schemas
npx prisma generate

# 4. Create and execute database migrations
npx prisma migrate dev --name <migration_name>

# 5. Compile TypeScript and build the production Next.js bundle
npm run build

# 6. Start the production server locally
npm run start
```
