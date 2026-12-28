<div align="center">

# SaltCrest Export

**Interactive B2B Himalayan salt product showcase and export enquiry website**

![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5.4-646CFF?logo=vite&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-Scroll%20Animations-88CE02?logo=greensock&logoColor=black)
![EmailJS](https://img.shields.io/badge/EmailJS-Quote%20Enquiries-FA8B00)
![CSS](https://img.shields.io/badge/CSS-Responsive%20UI-1572B6?logo=css3&logoColor=white)

</div>

**Project maintainer:** Fatima Ali  
**University:** Middlesex University Dubai  
**Degree:** BSc Artificial Intelligence and Data Science

## Overview

SaltCrest Export is a single-page website prototype for the international wholesale market, showcasing Himalayan salt products and explaining the export process. The website combines editorial product photography, animated scrolling, responsive components, a visual catalogue and a structured request-for-quote form.

Its goal is to give prospective business buyers a clear introduction to a salt supplier's offerings and a convenient way to enquire about bulk quantities and shipping requirements. It demonstrates a modern frontend implementation and email-based enquiry workflow rather than a complete transactional e-commerce or logistics platform.

The project title has been updated for this repository. The original application branding, layout, marketing content and screenshots remain intact.

## Features

| Feature | Description |
| --- | --- |
| Loading experience | Animated welcome interface introducing visitors to the site. |
| Landing section | Large hero typography, imagery and scroll cues introducing the supplier's product positioning. |
| Responsive layout | Section-based navigation and layouts for different viewport sizes. |
| Product catalogue | Himalayan salt grades, decorative handicrafts and animal salt licks presented with imagery and descriptive labels. |
| Export process | A visual timeline covering sourcing, processing, packaging and export. |
| Product gallery | A dedicated selection of raw salt, processed salt, handicrafts, licks and packaging images. |
| Quote request | Modal enquiry form with contact and company information, product requirements, volume, delivery terms and destination. |
| Email integration | Optional EmailJS configuration for delivering form submissions. |
| Motion and interaction | GSAP entrance effects, ScrollTrigger animations, ScrollSmoother, split-text motion and desktop cursor effects. |

## Interface preview

The seven screenshots below are the unmodified assets included in the supplied project. They are kept in `docs/screenshots/` and show the original website branding and content.

### Welcome and loading screen

The entry interface combines minimal typography, a logo and a welcome interaction before the main website is revealed.

![Welcome and loading screen](docs/screenshots/loading-welcome-interface.png)

### Hero and navigation

The opening section introduces the export-focused product range through a photographic background and animated headline. Navigation links provide access to the major sections, with a prominent request-for-quote action.

![Hero section and navigation](docs/screenshots/hero-section.png)

### About the supplier

A two-column section pairs mining imagery and business information with visual statistics. The original marketing statements are presented as supplied; commercial or sourcing claims have not been independently verified.

![About section](docs/screenshots/about-section.png)

### Product catalogue

A catalogue section introduces Himalayan salt grades, decorative products and additional product categories. Image panels complement the product descriptions.

![Product catalogue](docs/screenshots/products-section.png)

### Export process

The process section organizes the supplier workflow into four stages: sourcing, processing, packaging and export.

![Export process timeline](docs/screenshots/export-process-section.png)

### Contact section

The contact section provides the original business contact information and a quote-request action.

![Contact section](docs/screenshots/contact-section.png)

### Request-for-quote modal

The modal collects buyer and company details, product type, quantity, delivery terms, destination and supporting information. Its overlay is displayed over the main site.

![Request-for-quote modal](docs/screenshots/quote-request-modal.png)

## Product and export workflow

The website presents the product categories in an accessible visual format:

- **Himalayan salt:** industrial, food-grade and edible product categories.
- **Salt handicrafts:** lamps, décor and custom designs.
- **Animal salt licks:** product information for wholesale enquiries.
- **Packaging:** gallery imagery showing bulk export packaging.

The export process section follows a four-stage sequence:

```mermaid
flowchart LR
    S["Sourcing"] --> P["Processing"]
    P --> K["Packaging"]
    K --> E["Export"]
```

These are website content sections, not automated supply-chain operations or verified certifications.

## Application architecture

```mermaid
flowchart TD
    U["Website visitor"] --> A["React application"]
    A --> M["MainContainer"]
    M --> L["Loading and navigation"]
    M --> C["Landing, about, products, process, gallery, contact"]
    M --> Q["QuoteModal"]
    C --> G["GSAP and CSS transitions"]
    Q --> F["Client-side form state"]
    F -->|Configured EmailJS| E["EmailJS template / service"]
    F -->|Missing configuration| X["Direct email fallback message"]
```

The application is primarily a frontend built with React, TypeScript and Vite. State and user interactions are handled in components, while the browser-based EmailJS integration supports enquiry submission when configured. No custom backend API, database, checkout or payment processor is included.

The source also contains legacy 3D character utilities, Three.js and React Three Fiber dependencies, and portfolio components. These files are retained as supplied; they are not rendered by the current `MainContainer` composition. Do not interpret their presence as a completed 3D feature on the salt-export page.

## Technology stack

| Technology | Role |
| --- | --- |
| React 18 | Component-based UI and client-side state. |
| TypeScript | Typed frontend code and configuration. |
| Vite 5 | Development server and production build tooling. |
| CSS | Responsive layouts, styling and visual transitions. |
| GSAP | Timelines, scroll-based animation, smoothing and text effects. |
| React Icons | Interface icon components. |
| EmailJS | Browser-based enquiry submission. |
| Three.js / React Three Fiber | Supplied optional and legacy 3D components. |
| GitHub Actions | Existing build-and-deploy workflow for GitHub Pages. |
| ESLint | Source linting. |

## Quote-request workflow

1. A visitor selects the quote action from the navigation or contact section.
2. The application dispatches the custom `openQuoteModal` event.
3. `MainContainer` opens `QuoteModal` and the scroll smoother is paused.
4. The user enters details into the form.
5. If the EmailJS configuration is present, the form submits through `emailjs.send()`.
6. Successful submissions display a confirmation; failed or unconfigured submissions display the corresponding error or direct-email fallback.

### Email template mapping

The current form supplies the following template fields to EmailJS:

| Template field | Input |
| --- | --- |
| `from_name` | Requester name |
| `reply_to` | Contact email |
| `company` | Company name |
| `phone` | Contact telephone |
| `salt_type` | Product type |
| `volume` | Requested volume |
| `packaging` | Selected delivery terms (existing field mapping) |
| `destination` | Destination details |
| `message` | Additional message |

The original EmailJS parameter names and mappings are retained.

## Repository structure

```text
SaltCrest-Export/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── docs/
│   └── screenshots/              # Seven original interface captures
├── public/
│   ├── images/                   # Original product and supporting images
│   ├── draco/                    # Decoder assets
│   └── models/                   # Supplied 3D resources
├── src/
│   ├── App.tsx
│   ├── main.tsx
│   ├── components/
│   │   ├── Landing.tsx
│   │   ├── Navbar.tsx
│   │   ├── About.tsx
│   │   ├── Products.tsx
│   │   ├── Process.tsx
│   │   ├── Gallery.tsx
│   │   ├── Contact.tsx
│   │   ├── QuoteModal.tsx
│   │   ├── Character/
│   │   ├── styles/
│   │   └── utils/
│   ├── context/
│   └── data/
├── .gitignore
├── index.html
├── package.json
├── package-lock.json
├── vite.config.ts
├── tsconfig.json
├── eslint.config.js
├── LICENSE
└── README.md
```

The outer archive folder has been removed, allowing this structure to appear directly at the repository root. The original copyright and permission notice remains intact.

## Getting started

### Prerequisites

- A Node.js and npm environment compatible with the supplied Vite and TypeScript versions. The existing GitHub Actions workflow uses Node.js 20.
- A working internet connection to install npm dependencies and load configured external services.

### 1. Install dependencies

Clone the repository from GitHub and navigate to its root (the directory containing `package.json`).

```bash
npm ci
```

### 2. Run locally

```bash
npm run dev
```

Open the address printed by Vite in the Terminal. The original script uses `vite --host`.

The existing Vite configuration sets its base path to `/Khewera-Salt-Co-2.0/`. The development URL can therefore include that existing path.

### 3. Configure the quote form (optional)

Create a private `.env` file at the project root:

```dotenv
VITE_EMAILJS_SERVICE_ID=your_service_id
VITE_EMAILJS_TEMPLATE_ID=your_template_id
VITE_EMAILJS_PUBLIC_KEY=your_public_key
```

| Variable | Purpose |
| --- | --- |
| `VITE_EMAILJS_SERVICE_ID` | Identifies the configured EmailJS service. |
| `VITE_EMAILJS_TEMPLATE_ID` | Selects the enquiry template. |
| `VITE_EMAILJS_PUBLIC_KEY` | Public browser integration key. |

The original `.gitignore` excludes `.env`. Vite variables exposed to the client are visible in built JavaScript, so never use them for private service credentials.

Without this configuration, webpage navigation and catalogue presentation do not require EmailJS; the form displays the original direct-email fallback rather than sending an enquiry.

Use a test EmailJS account and a recipient you control to evaluate submissions. Do not send test messages to the contact addresses supplied in the original site without authorization.

### 4. Production build

```bash
npm run build
```

This invokes TypeScript compilation and the Vite production build, generating output under `dist/`.

Preview:

```bash
npm run preview
```

Lint:

```bash
npm run lint
```

## Deployment

The repository includes its original `.github/workflows/deploy.yml` automation. It runs on pushes to `main` or manual dispatch, uses Node.js 20 and runs `npm ci` and `npm run build`. The workflow passes the three configured EmailJS variables at build time and publishes `dist/` to the GitHub Pages deployment branch.

If the project is hosted under a new repository name, the base path in `vite.config.ts` must be adjusted to match the actual publication path before deployment. It is intentionally unchanged in this portfolio package.

If the aim is to showcase source code only, disable the deployment workflow in the new repository's Actions settings before uploading. Review the original branding, contact information, marketing claims and image permissions before deploying or making the repository public.

Verify that the GSAP version and deployment usage comply with the applicable package terms. Several animation plugins are imported by the source, and their installation or compatibility has not been verified in a running build.

## Project scope

- The website is a frontend prototype for business-to-business enquiries, not a full export management or purchasing system.
- The existing screenshots, source code, dependency manifests and technical configurations are preserved.
- The original archive included an unrelated personal CV in the public-assets directory. That PDF is excluded from this portfolio package; an unused legacy social component still references its original filename, so that legacy link will not resolve if the component is later enabled.
- The supplied `character.glb` file is a Git LFS pointer, not the full model. The encrypted character asset remains included. Legacy 3D resources and their compatibility have not been tested.
- No external enquiries have been submitted, and no data about actual company operations, export orders or product certifications has been independently validated.
- The project is not runtime tested in this package.

## Project maintainer

**Fatima Ali**  
BSc Artificial Intelligence and Data Science  
Middlesex University Dubai
