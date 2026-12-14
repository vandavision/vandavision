<!-- Bespoke Editorial Header -->
<p align="center">
  <a href="https://vandavision.ir">
    <img src="./assets/header.svg" width="100%" alt="VandaVision - Senior Full-Stack Engineer (Backend & Infrastructure)" />
  </a>
</p>

<!-- Direct Links -->
<p align="center">
  <a href="https://vandavision.ir">
    <img src="https://img.shields.io/badge/Website-vandavision.ir-B91C1C?style=flat-square&labelColor=191015&logo=vercel&logoColor=F87171" alt="Website" />
  </a>
  <a href="https://t.me/vanda_vision">
    <img src="https://img.shields.io/badge/Telegram-%40vanda__vision-B91C1C?style=flat-square&labelColor=191015&logo=telegram&logoColor=F87171" alt="Telegram" />
  </a>
  <a href="mailto:vanda.vision@aol.com">
    <img src="https://img.shields.io/badge/Email-vanda.vision%40aol.com-B91C1C?style=flat-square&labelColor=191015&logo=gmail&logoColor=F87171" alt="Email" />
  </a>
</p>

I architect, build, and operate web systems end to end — from PostgreSQL data modeling, concurrency-safe Django services, and asynchronous workers to strict TypeScript/Next.js frontends and self-hosted Ubuntu infrastructure.

Most of my commercial work runs in private client repositories covering e-commerce, educational platforms, and deployment automation. Rather than listing surface-level tools, the notes below summarize the concrete engineering patterns, architectural trade-offs, and operational standards I apply in production.

<br />

<!-- Production Architecture & Patterns -->
<p align="center">
  <img src="./assets/divider-patterns.svg" width="100%" alt="Production Architecture and Patterns" />
</p>

- **Concurrency & Transactional Integrity:** Preventing stock-reservation and checkout race conditions with `transaction.atomic()`, pessimistic row locking (`select_for_update()`), atomic `F()` expressions, and database-level unique and check constraints rather than relying on application-side checks.
- **Reliable Asynchronous Execution:** Dispatching Celery background tasks strictly inside `transaction.on_commit()` hooks so workers never read uncommitted state, paired with idempotency keys and bounded exponential backoff retries.
- **Zero-Downtime Schema Migrations:** Rolling out PostgreSQL schema changes through expand/contract phases (nullable or `db_default` columns, concurrent index creation, and `NOT VALID` foreign keys validated post-deploy) to avoid `ACCESS EXCLUSIVE` table locks under live traffic.
- **Frontend & Search Pipelines:** Enforcing strict TypeScript contracts, predictable SSR/ISR rendering boundaries in Next.js and React without hydration drift, Core Web Vitals budgets, and automated CI generation of `robots.txt`, `sitemap.xml`, JSON-LD schema, and `llms.txt`.
- **Self-Hosted Infrastructure & Reproducibility:** Running isolated Docker Compose stacks on Ubuntu LTS behind Nginx reverse proxies with container health checks, graceful worker shutdowns, automated Certbot TLS, Cloudflare edge routing, and **Prod-Kit** (a modular PowerShell scaffolding suite eliminating environment drift).

<br />

<!-- Engineering Ownership & Standards -->
<p align="center">
  <img src="./assets/divider-ownership.svg" width="100%" alt="Engineering Ownership and Standards" />
</p>

- **Architectural Trade-offs:** Defaulting to a **Modular Monolith** with strict domain boundaries over premature microservices when transactional consistency, low operational overhead, and fast iteration outweigh independent service scaling.
- **Security & Technical Debt Audits:** Auditing existing Django and DRF codebases to close authorization gaps, eliminate N+1 query bottlenecks, enforce migration safety, and refactor tightly coupled modules into testable SOLID components.
- **Delivery Standards & Handoff:** Establishing repeatable CI/CD pipelines, deterministic server provisioning scripts, and clear operational runbooks across client deliveries and internal repositories.

<br />

<!-- Core Production Stack -->
<p align="center">
  <img src="./assets/divider-stack.svg" width="100%" alt="Core Production Stack" />
</p>

<table align="center" width="100%">
  <tr>
    <td width="26%"><b>Backend &amp; Data</b></td>
    <td>
      <img src="https://img.shields.io/badge/Python-191015?style=flat-square&logo=python&logoColor=F87171" alt="Python" />
      <img src="https://img.shields.io/badge/Django-191015?style=flat-square&logo=django&logoColor=F87171" alt="Django" />
      <img src="https://img.shields.io/badge/Django%20REST-191015?style=flat-square&logo=django&logoColor=F87171" alt="Django REST" />
      <img src="https://img.shields.io/badge/PostgreSQL-191015?style=flat-square&logo=postgresql&logoColor=F87171" alt="PostgreSQL" />
      <img src="https://img.shields.io/badge/Redis-191015?style=flat-square&logo=redis&logoColor=F87171" alt="Redis" />
      <img src="https://img.shields.io/badge/Celery-191015?style=flat-square&logo=celery&logoColor=F87171" alt="Celery" />
    </td>
  </tr>
  <tr>
    <td width="26%"><b>Frontend &amp; Web</b></td>
    <td>
      <img src="https://img.shields.io/badge/TypeScript-191015?style=flat-square&logo=typescript&logoColor=F87171" alt="TypeScript" />
      <img src="https://img.shields.io/badge/React-191015?style=flat-square&logo=react&logoColor=F87171" alt="React" />
      <img src="https://img.shields.io/badge/Next.js-191015?style=flat-square&logo=nextdotjs&logoColor=F87171" alt="Next.js" />
      <img src="https://img.shields.io/badge/Vite-191015?style=flat-square&logo=vite&logoColor=F87171" alt="Vite" />
      <img src="https://img.shields.io/badge/Tailwind%20CSS-191015?style=flat-square&logo=tailwindcss&logoColor=F87171" alt="Tailwind CSS" />
    </td>
  </tr>
  <tr>
    <td width="26%"><b>Infrastructure &amp; CI/CD</b></td>
    <td>
      <img src="https://img.shields.io/badge/Docker-191015?style=flat-square&logo=docker&logoColor=F87171" alt="Docker" />
      <img src="https://img.shields.io/badge/Nginx-191015?style=flat-square&logo=nginx&logoColor=F87171" alt="Nginx" />
      <img src="https://img.shields.io/badge/Ubuntu%20LTS-191015?style=flat-square&logo=ubuntu&logoColor=F87171" alt="Ubuntu LTS" />
      <img src="https://img.shields.io/badge/GitHub%20Actions-191015?style=flat-square&logo=githubactions&logoColor=F87171" alt="GitHub Actions" />
      <img src="https://img.shields.io/badge/Cloudflare-191015?style=flat-square&logo=cloudflare&logoColor=F87171" alt="Cloudflare" />
      <img src="https://img.shields.io/badge/Vercel-191015?style=flat-square&logo=vercel&logoColor=F87171" alt="Vercel" />
    </td>
  </tr>
</table>

<br />

<!-- Footer -->
<p align="center">
  <img src="./assets/footer.svg" width="100%" alt="VandaVision Footer" />
</p>