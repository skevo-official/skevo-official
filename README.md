<!-- ======================================================================= -->
<!-- SKEVO OFFICIAL — GITHUB PROFILE README (skevo-official/skevo-official)  -->
<!-- ======================================================================= -->

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:312E81,100:4F46E5&height=210&section=header&text=Skevo&fontSize=72&fontColor=FFFFFF&fontAlignY=38&desc=Sketch%20Systems.%20Evolve%20Architecture.&descSize=20&descAlignY=60&animation=fadeIn" width="100%" alt="Skevo — Sketch Systems. Evolve Architecture." />
</div>

<p align="center">
  <strong>Visual Software Architecture &amp; System Design Studio</strong><br/>
  Design system flows, ER diagrams, and UI screens • Convert images via OCR + Vision AI • Validate &amp; load-test APIs • Generate 10-element AI build prompts.
</p>

<p align="center">
  <a href="https://github.com/skevo-official">
    <img src="https://img.shields.io/badge/Skevo-Official-4F46E5?style=for-the-badge&logo=github&logoColor=white" alt="Skevo Official" />
  </a>
  <img src="https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React_Flow-Canvas-FF0072?style=for-the-badge&logo=react&logoColor=white" alt="React Flow" />
  <img src="https://img.shields.io/badge/Supabase-Auth_%26_DB-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Prisma-ORM-2D3748?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma" />
</p>

<p align="center">
  <a href="#-about-skevo">About</a> •
  <a href="#-core-platform-features">Features</a> •
  <a href="#-how-skevo-works">Workflow</a> •
  <a href="#-tech-stack--security">Tech Stack</a> •
  <a href="#-targeted-capabilities">Capabilities</a>
</p>

---

## ⚡ About Skevo

**Skevo** (*Sketch Systems. Evolve Architecture.*) is a developer-first **visual software architecture and system design platform**. Instead of switching between disconnected whiteboards, ERD tools, load-testing scripts, and AI prompt editors, Skevo unifies the entire architecture lifecycle in one interactive workspace:

- **Sketch & Model** distributed systems, microservices, database schemas (**ER Diagrams**), and **UI Screen** flows on an infinite canvas.
- **Reverse-Engineer** existing architecture diagrams or screenshots into editable nodes using **Tesseract.js OCR + Vision AI**.
- **Stress-Test & Validate** your architecture with automated bottleneck checks and **dual-mode load testing** (Diagram Simulation + Real HTTP API Load Testing).
- **Ship Faster** by exporting structured **10-Element Frontend & Backend AI Build Prompts** (with User Stories) tailored to Beginner, Intermediate, and Advanced coding levels.

---

## 🧩 Core Platform Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎨 Infinite Architecture Canvas</h3>
      <p>
        Built with <strong>React Flow &amp; Zustand</strong> for smooth, responsive diagramming across System Flows, ER Tables, Containers, Decision Diamonds, and UI Screens with snap-to-grid, minimap, and alignment guides.
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🤖 AI Architect &amp; 10-Element Prompts</h3>
      <p>
        Step-by-step AI Architect builds ERDs, system flows, and UI screens live, then compiles production-ready <strong>Frontend &amp; Backend AI Build Prompts</strong> + User Stories across <strong>Beginner, Intermediate &amp; Advanced</strong> levels.
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📸 OCR + Vision AI Image-to-Diagram</h3>
      <p>
        Upload whiteboard photos, system screenshots, or architecture diagrams. Skevo extracts components and relationships via <strong>Tesseract.js OCR</strong> and Vision AI directly onto your editable canvas.
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🚀 Dual-Mode Load Testing Studio</h3>
      <p>
        Run <strong>Architecture Diagram Simulations</strong> to detect bottlenecks and single points of failure, or execute <strong>Real HTTP API Load Tests</strong> with live latency, throughput, and error-rate metrics.
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📦 Multi-Format Import &amp; Export</h3>
      <p>
        Import diagrams from <strong>Images, JSON (Merge/Replace), or Code/ZIP</strong>. Export high-resolution deliverables anytime as <strong>JSON, SVG, PNG, JPG, WEBP, or PDF</strong>.
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🔐 Security &amp; DPDP Compliance</h3>
      <p>
        Engineered with separated frontend/backend security layers, rotating <strong>AES-256-GCM</strong> encrypted API gateway, rate limiting, Supabase Auth guards, and <strong>DPDP Act 2023</strong> consent &amp; audit logging.
      </p>
    </td>
  </tr>
</table>

---

## 🔄 How Skevo Works

```mermaid
flowchart LR
    A["💡 Idea / Prompt / Screenshot / Code"] --> B["🤖 AI Architect & OCR Extractor"]
    B --> C["🎨 Interactive Canvas\n(System Flow • ERD • UI Screens)"]
    C --> D["🔍 Architecture Validator"]
    D --> E["⚡ Dual-Mode Load Testing\n(Simulation & Real HTTP API)"]
    E --> F["📝 10-Element AI Build Prompts\n& Multi-Format Export"]
```

---

## 🛠️ Tech Stack & Security

<div align="center">

| Layer | Technologies |
| :--- | :--- |
| **Frontend & Canvas** | Next.js 16 • TypeScript • React Flow • Zustand |
| **AI & Extraction** | AI Architect • Tesseract.js OCR • Vision AI |
| **Backend & Scaling** | Node.js `node:cluster` Load Balancer • Encrypted Gateway (`AES-256-GCM`) • Rate Limiter |
| **Database & Auth** | Supabase (PostgreSQL + Auth) • Prisma ORM • Normalized 3NF Schema |
| **Compliance** | DPDP Act 2023 Consent Management • Cookie Preferences • Immutable Audit Logs |

</div>

---

## 🎯 Targeted Capabilities

<details>
<summary><strong>Click to explore supported architecture workflows &amp; prompt outputs</strong></summary>
<br/>

- **Architecture Domains:** Microservices, ERP & E-Commerce, FinTech & Payments, AI/ML Pipelines, Healthcare & EdTech, Cloud Infrastructure, Security & Auth.
- **Node Types:** System Services, Databases, Caches, Load Balancers, ER Tables (with PK/FK columns), UI Screens, Containers, Notes, and Decision Nodes.
- **AI Prompt Customization:** Generates structured 10-element Frontend & Backend specifications adapted to **Beginner**, **Intermediate**, and **Advanced** developer experience levels.
- **Export Formats:** `JSON`, `SVG`, `PNG`, `JPG`, `WEBP`, `PDF`.

</details>

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:4F46E5,50:312E81,100:0F172A&height=110&section=footer&text=Built%20for%20Architects%20%26%20Developers&fontSize=18&fontColor=E2E8F0&fontAlignY=65" width="100%" alt="Skevo Footer" />
</div>
