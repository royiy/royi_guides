# Royi Guides — מדריכים ל-DevOps בעברית

A Hebrew, RTL technical documentation site with practical, hands-on guides for DevOps, cloud and IT infrastructure — written from real system-administration experience.

**Live site:** https://royi-guides.vercel.app/

## What is inside

Guides and references covering, among other topics:

- **DevOps:** Git, CI/CD, Docker, Kubernetes, Helm, Terraform, Ansible, Jenkins
- **Cloud:** AWS, Azure, Google Cloud Platform
- **Systems:** Linux, Windows Server, VMware, PowerShell
- **Networking & security:** networking fundamentals, Check Point, Fortinet
- **AI & APIs:** practical notes and references

The goal is simple: clear Hebrew explanations with commands and examples you can actually run, instead of theory alone.

## Tech stack

- [Astro](https://astro.build/) with the [Starlight](https://starlight.astro.build/) documentation theme
- Hebrew-first, right-to-left (RTL) layout
- Sitemap generation for SEO
- Deployed on [Vercel](https://vercel.com/)

## Run locally

```bash
npm install
npm run dev
```

Then open the local URL Astro prints (by default `http://localhost:4321`).

Build and preview the production site:

```bash
npm run build
npm run preview
```

## Project structure

```text
src/content/docs/   Guide pages (Markdown / MDX), organized by topic
src/components/     Custom Astro components (e.g. footer)
src/styles/         Custom CSS, including RTL adjustments
public/             Static assets
astro.config.mjs    Site, sidebar and Starlight configuration
```

## Author

Built and maintained by **Royi Yahud** — Cloud & DevOps Infrastructure Engineer.
Portfolio: https://royiy.github.io/
