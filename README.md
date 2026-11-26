<p align="center">
  <img src="assets/tabforge-logo-dark.png" alt="TAB Forge — Industrial PCP & Engineering Platform" width="380" />
</p>

# TAB Forge — Industrial PCP, CAD 3D & Shop-Floor Traceability Platform

> An end-to-end Production Planning & Control (PCP), Autodesk Inventor CAD integration, and real-time shop-floor traceability platform engineered for industrial manufacturing at **MRSUL Elevadores**. Connects 3D engineering assemblies directly to laser cutting, folding, welding, thermal QR labeling, and mobile 3D assembly guidance.

---

## System Overview

**TAB Forge** bridges the gap between Mechanical Engineering (CAD) and the factory floor. Instead of relying on disconnected spreadsheets and paper drawings, engineers publish assemblies directly from **Autodesk Inventor** into a centralized PostgreSQL database—automatically generating interactive **3D `.glb` models**, **2D `.dxf` cutting profiles**, **PDF technical sheets**, structured **BOM trees**, and **90×90 mm thermal QR code labels** for real-time production tracking.

---

## Key Features & Capability Modules

### 1. Direct Autodesk Inventor CAD Integration (`InventorMaterialManager`)
- **One-Click Publishing**: Custom C#/.NET Autodesk Inventor Add-in that extracts full BOM hierarchies, part dimensions, sheet-metal thicknesses, materials, and quantities directly from active assemblies.
- **Automated Multi-Format Export**: Generates `.glb` 3D geometry, `.dxf` flat patterns for CNC laser cutting, and revision-controlled technical PDF drawings in a single pipeline.
- **Revision Control & Integrity**: Tracks drawing revisions across projects so operators on the shop floor always build against the latest approved engineering release.

### 2. Interactive 3D CAD Viewer & Exploded BOM Inspection
- **Zero-Install WebGL 3D Viewer**: Powered by **Three.js**, enabling engineers, supervisors, and shop-floor operators to orbit, section, isolate components, and inspect complex assemblies right from desktop or mobile browsers.
- **Exploded Assembly & Part Highlighting**: Interactive exploded views with real BOM component identification (plates, sheaves, SKF bearings, retaining rings, fasteners, bushings) to eliminate assembly ambiguity.
- **Technical Wireframe & Metrology Mode**: Hidden-Line Removal (HLR) CAD blueprint projections (`SIDE`/`END` orthographic views, dimensional callouts, and tolerance inspection overlays).

### 3. Production Planning & Control (PCP) & Work Order Tracking
- **Stage-by-Stage Fabrication Pipeline**: Real-time tracking across Laser Cutting, CNC Bending, Machining, Welding, Painting, Sub-Assembly, and Final Quality Control.
- **WebSocket Live Synchronization**: Instant status propagation across control-room dashboards and shop-floor terminals via native WebSockets (`ws`).
- **Bottleneck & Progress Analytics**: Project-level completion percentages, pending part queues, and batch priority scheduling.

### 4. Industrial 90×90 mm Thermal QR Labeling & Traceability
- **Physical-to-Digital Link**: Every manufactured part and sub-assembly receives a high-contrast thermal QR code label containing project code, part number, material, thickness, and batch metadata.
- **Instant Shop-Floor Scanning**: Built-in mobile camera QR scanner (`html5-qrcode`) lets any operator scan a physical part to immediately open its 3D assembly model, 2D PDF drawing, and log production stage completion.

### 5. CNC Laser Cutting & DXF Profile Pipeline
- **Automated DXF Parsing**: Parses 2D `.dxf` geometry (`dxf-parser`) for cutting preview, dimensional verification, and nesting batch preparation.
- **Batch Exports**: Generates downloadable ZIP packages (`archiver`) and structured Excel BOM/production reports (`xlsx`) for external laser/machining partners.

### 6. Quality Assurance, Inspection & Instant Technical Reports
- **Digital Checklists & Non-Conformity Logs**: Captures dimensional tolerances, assembly verification checkpoints, and photo evidence per serial/project unit.
- **Automated PDF Documentation**: Server-side PDF composition (`pdf-lib`) for production dossiers, shipping checklists, and maintenance handoff reports.

### 7. Role-Based Access Control (RBAC) & Enterprise Security
- **Granular Permissions**: Dedicated roles for Engineering, PCP Planners, Shop-Floor Operators, Quality Inspectors, and Management via JWT authentication.
- **Self-Hosted Infrastructure**: Designed for on-premise / private-cloud industrial deployment with full data ownership.

---

## Technology Stack & Architecture

- **CAD Integration**: Autodesk Inventor API Add-in (C# / .NET)
- **Frontend**: React 19, TypeScript, Vite, Tailwind CSS v4, Lucide Icons
- **3D & Technical Rendering**: Three.js (GLB/GLTF HLR & PBR), `pdfjs-dist`, `dxf-parser`
- **Shop-Floor Mobility**: `html5-qrcode`, `qrcode.react` (90×90 mm thermal QR workflow)
- **Backend & Realtime**: Node.js, Express, TypeScript, WebSockets (`ws`), JWT Auth
- **Database & ORM**: PostgreSQL (Self-Hosted Supabase PostgreSQL), Prisma ORM
- **Document & Batch Generation**: `pdf-lib`, `xlsx`, `archiver`

---

## Proprietary Code Notice

This repository is maintained for **showcase and portfolio presentation purposes only**. The source code, Autodesk Inventor Add-in, database schemas, and proprietary CAD assets belong exclusively to **MRSUL Elevadores / TAB Forge**.

---

## 🎥 System Demonstration

### 3D CAD Blueprint Motion (Real `.glb` HLR Wireframe, Metrology & Exploded BOM)
<p align="center">
  <img src="gifs/cad-blueprint-motion.gif" alt="TAB Forge 3D CAD Blueprint Motion" width="720" />
</p>

### Platform Showcase & Shop-Floor Workflow
<p align="center">
  <img src="gifs/system-showcase.gif" alt="TAB Forge PCP System Showcase" width="640" />
</p>

### 90×90 mm Industrial Thermal QR Label Specification
<p align="center">
  <img src="gifs/thermal-label-motion.gif" alt="Industrial Thermal QR Label 90x90mm" width="640" />
</p>

### Mobile 3D CAD Assembly Viewer on the Shop Floor
<p align="center">
  <img src="gifs/mobile-3d-viewer.gif" alt="Mobile 3D CAD Viewer" width="640" />
</p>

### Technical Blueprint Sheets
<p align="center">
  <img src="assets/blueprint-01-thermal-label.png" alt="Blueprint 01 - Thermal Label 90x90mm" width="32%" />
  <img src="assets/blueprint-02-3d-mobile-viewer.png" alt="Blueprint 02 - Mobile 3D Viewer" width="32%" />
  <img src="assets/blueprint-03-maintenance-report.png" alt="Blueprint 03 - Instant Technical Report" width="32%" />
</p>

---

© 2026 TAB Forge / MRSUL — All Rights Reserved.
