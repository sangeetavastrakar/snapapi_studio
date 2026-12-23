&lt;p align=&quot;center&quot;&gt;
  &lt;img src=&quot;./logo.png&quot; alt=&quot;SnapAPI Studio Logo&quot; width=&quot;220&quot; /&gt;
&lt;/p&gt;

&lt;h1 align=&quot;center&quot;&gt;SnapAPI Studio v1.0&lt;/h1&gt;

&lt;p align=&quot;center&quot;&gt;
  &lt;strong&gt;Instant No-Code REST API &amp;amp; JSON Database Studio&lt;/strong&gt;&lt;br /&gt;
  Design schemas, test live CRUD &amp;amp; webhooks, generate realistic mock data, and export production-ready &lt;strong&gt;Spring Boot 3.4&lt;/strong&gt;, &lt;strong&gt;Node.js Express&lt;/strong&gt;, &lt;strong&gt;Python FastAPI&lt;/strong&gt;, &lt;strong&gt;Docker&lt;/strong&gt; &amp;amp; &lt;strong&gt;Postman v2.1&lt;/strong&gt; projects in one click — &lt;strong&gt;100% client-side, zero signup&lt;/strong&gt;.
&lt;/p&gt;

&lt;p align=&quot;center&quot;&gt;
  &lt;a href=&quot;https://www.google.com/search?q=https://sangeetavastrakar.github.io/snapapi\_studio/&quot;&gt;
    &lt;img src=&quot;https://www.google.com/search?q=https://img.shields.io/badge/Live%2520Demo-Launch%2520SnapAPI-10b981%3Fstyle%3Dfor-the-badge&quot; alt=&quot;Live Demo&quot; /&gt;
  &lt;/a&gt;
  &lt;img src=&quot;https://www.google.com/search?q=https://img.shields.io/badge/Version-v1.0-3b82f6%3Fstyle%3Dfor-the-badge&quot; alt=&quot;Version v1.0&quot; /&gt;
  &lt;img src=&quot;https://img.shields.io/badge/License-MIT-f59e0b?style=for-the-badge&quot; alt=&quot;MIT License&quot; /&gt;
  &lt;img src=&quot;https://www.google.com/search?q=https://img.shields.io/badge/Client--Side-100%2525%2520Private-8b5cf6%3Fstyle%3Dfor-the-badge&quot; alt=&quot;100% Client-Side&quot; /&gt;
&lt;/p&gt;

---

## Live Demo

Open SnapAPI Studio directly in your browser (no installation required):

**[https://sangeetavastrakar.github.io/snapapi\_studio/](https://www.google.com/search?q=https://sangeetavastrakar.github.io/snapapi_studio/)**

---

## Key Features

### Multi-Project Workspace & 25 Templates
- **Projects Hub → Collections Architecture** with custom `Group ID (com.xxx)`, `Artifact ID`, Java base package, port, and MongoDB database name.
- **25 1-Click Project Templates** (E-Commerce, Hospital, School, Library, POS, Digital Newspaper, LMS, Salon, CRM, Grocery, Laundry, Garage, Hostel, Pet Care, Studio, and more).
- **Move / Clone Collections** across projects or duplicate inside the same workspace.
- **Workspace Backup & Restore (`.snapapi.json`)** — export/import your full workspace or a single project in 1–2 seconds.

### Visual Schema, Database & Testing
- **23 Smart Data Types** including `Stock`, `Currency`, `Status`, `Rating`, `UUID`, `SKU`, `JSON`, `Location`, `LiveTime`, `Password`, `Color`, `Slug`, and `FileURL`.
- **Smart Foreign Key Linking & Join Preview** — fields ending in `Id` automatically link to matching collections in the same project.
- **Field Auto-Validation Rules** (`Required`, `Unique`, `Email`, `Min/Max`, `Regex`, custom error messages).
- **Live Database Table** with **Pagination**, **Multi-Sort** (`Shift + Click`), **Column Toggle**, **CSV/JSON Bulk Import**, and **Undo / Redo (`Ctrl + Z` / `Ctrl + Y`)**.
- **Bulk Mock Data Generator** — insert 10, 25, 50, or 100 realistic records (`+91` phone numbers, cities, names, SKUs, prices) with automatic FK linking.
- **Smart Stock & Backorder Engine** with Strict Guard (`409 Conflict`), Backorder mode, Low/Out-of-Stock alerts, and full Stock Ledger.
- **Live API Playground + Swagger-style API Docs** with 1-click Copy cURL / Fetch / Axios and **Chart.js Analytics**.
- **Global Command Palette (`Ctrl + K`)** to jump across projects, collections, API endpoints, themes, and quick actions.

### Security, Automation & Production Export
- **RBAC Permissions Builder** (`PUBLIC` / `USER` / `ADMIN` per HTTP method) exported directly into `SecurityConfig.java`.
- **Webhook Event Simulator** for `record.created`, `record.updated`, `record.deleted`, `stock.low`, and `stock.out`, plus `WebhookService.java` export.
- **Multi-Backend Code Export:**
  - **Spring Boot 3.4 + MongoDB (Java 21)** — IntelliJ-ready Maven ZIP with Models, Repositories, Services, Controllers, `SecurityConfig.java`, `WebhookService.java`, and `JWT Auth` toggle.
  - **Node.js Express + Mongoose** starter.
  - **Python FastAPI** starter.
- **Multi-Environment Config:** `application.properties`, `application-dev.properties`, `application-prod.properties`, and `.env.example`.
- **Docker Export:** Multi-stage production `Dockerfile`, `.dockerignore`, and `docker-compose.yml` (API + MongoDB with healthcheck).
- **Postman Collection v2.1.0 Export (`.postman_collection.json`)** ready for instant import.

### Experience & Design
- **6 Live Themes:** Itachi Uchiha (default), Gojo Satoru, Shri Hanuman, Dark, Light, and System Default.
- **Built-in BG Music Player** with custom MP3 playlist upload + toggleable Web Audio UI Sound FX.
- **Fully Responsive** — tuned for phones (`360px+`), tablets, laptops, desktops, and ultrawide screens.

---

## How to Run an Exported Backend

### Option 1: Docker (Recommended)
```bash
unzip <your-project>.zip
cd <your-project>
docker-compose up --build
```

### Option 2: IntelliJ IDEA / Maven
1. Open the **Spring Boot Export** tab in SnapAPI Studio and click **Download ZIP**.
2. Extract the ZIP and open the folder in **IntelliJ IDEA**.
3. Wait for Maven dependencies to sync and make sure MongoDB is running locally (or set `MONGODB_URI`).
4. Run `SnapApiApplication.java`.

---

## Privacy & Local Storage

SnapAPI Studio runs **100% inside your browser**:
- Zero signup, zero login, zero tracking, and zero external backend servers.
- All projects, schemas, records, and settings are stored locally in your browser (`localStorage`).
- Use **Backup (`.snapapi.json`)** anytime to safely move or back up your data across devices.

---

## Contributing

Contributions, bug reports, and feature ideas are welcome! Feel free to open an issue or submit a pull request.

## License

This project is licensed under the **MIT License** — see the [LICENSE](https://www.google.com/search?q=./LICENSE) file for details.

---

&lt;p align=&quot;center&quot;&gt;
  Built with ❤️ by &lt;a href=&quot;https://www.google.com/search?q=https://github.com/sangeetavastrakar&quot;&gt;sangeetavastrakar&lt;/a&gt;
&lt;/p&gt;
