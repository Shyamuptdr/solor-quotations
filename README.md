# The Patidar Solar Solutions — Solar Proposal Generator

A single-file, mobile-responsive **8-page A4 Solar Proposal Builder & Direct PDF Generator** built for **The Patidar Solar Solutions**. Enter project and commercial details, preview the complete formatted proposal live on desktop or mobile, and download a print-ready A4 PDF directly in the browser—no print dialog required.

---

## Features

### 8-Page A4 Proposal Structure
1. **Cover Page:** Full-width hero banner, company logo, plant capacity (`kWp`), client details, optional client GSTIN (hidden automatically when left blank), formatted proposal date (`DD/MM/YYYY`), and company contact footer.
2. **Welcome Letter:** Branded welcome letter with a customizable recipient greeting (`Hello <Name>,`).
3. **Project Specifications:** Plant capacity, dropdowns for **Structure Type** (13 industry-standard types + `None`) and **Inverter Details** (8 types + `None`), **Project Location Satellite Map** (default map, live auto-fetch by city/address, or custom screenshot upload), and a **3D Solar Plant Layout** upload panel.
4. **Commercial Offer:** Real-time GST calculator (`Basic System Cost + GST = Total Project Cost`), standard commercial notes (30-day validity), fixed payment terms, and a structured **Payment & Bank Details** card (Bank Name, Account Name, Account No., IFSC, SWIFT Code, Branch, and GSTIN).
5. **Bill of Material (BOM):** Full-page styled table pre-filled with 10 standard solar EPC components. Supports adding/removing rows, manual quantity/unit/description edits, and uploading multiple **brand logos** per row (leaves the Make column blank if no logo is uploaded).
6. **Project Timeline & Scope of Work:** 4-stage SVG project roadmap (Design, Procurement, Installation, Commissioning) paired with **Our Scope** and **Customer Scope** lists.
7. **Solar Terms & Conditions:** Branded blue section with standard commercial terms and a rooftop installation banner photo.
8. **Thank You Page:** Closing page featuring the company logo and contact card.

### Technical Highlights
- **Direct PDF Download:** Uses `html2canvas` and `jsPDF` to export all 8 pages at crisp A4 dimensions (`210mm × 297mm`) with automatic file naming (e.g., `Client_Name_150kW_Proposal.pdf`).
- **Mobile-Responsive Live Preview:** Dynamically scales the `794px` A4 preview to fit mobile and tablet screens cleanly without horizontal overflow or cut-off pages.
- **Interactive Date Picker:** HTML5 `type="date"` calendar input formatted cleanly as `DD/MM/YYYY` on the proposal cover.
- **Centralized Configuration:** Update images, contact details, GSTIN, and bank details from a single `CONFIG` object in `index.html`.

---

## Project Structure

Keep all files in the same directory:

```text
proposal-generator/
├── index.html      # Main single-file web application
├── logo.png        # Company logo (used on pages, header, and browser favicon)
├── poster.jpg      # Page 1 cover hero banner image
├── solar2.jpg      # Page 3 project specifications top banner image
├── solar1.jpg      # Page 7 terms & conditions bottom photo
└── README.md       # Project documentation
```

---

## How to Run

Because `html2canvas` captures local images (`./logo.png`, `./poster.jpg`, `./solar1.jpg`, `./solar2.jpg`) onto a canvas for PDF export, serve the folder over **HTTP/HTTPS** instead of opening `index.html` directly via `file://`.

### Option 1: VS Code Live Server (Recommended)
1. Open the project folder in **Visual Studio Code**.
2. Install the **Live Server** extension.
3. Right-click `index.html` and choose **Open with Live Server**.

### Option 2: Python Local Server
```bash
cd proposal-generator
python -m http.server 8000
```
Open `http://localhost:8000` in your browser.

---

## Configuration

Update company branding, contact info, GSTIN, and bank details inside the `CONFIG` object in `<script>` (`index.html`):

```javascript
const CONFIG = {
  COMPANY_LOGO_URL: "./logo.png",
  COVER_BANNER_URL: "./poster.jpg",
  SPECS_BANNER_URL: "./solar2.jpg",
  TERMS_PHOTO_URL: "./solar1.jpg",

  DEFAULT_MAP_URL: "[https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/export?bbox=75.56,21.79,75.66,21.86&bboxSR=4326&size=700,450&format=jpg&f=image](https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/export?bbox=75.56,21.79,75.66,21.86&bboxSR=4326&size=700,450&format=jpg&f=image)",
  FALLBACK_MAP_URL: "[https://images.unsplash.com/photo-1524661135-423995f22d0b?auto=format&fit=crop&w=1000&q=80](https://images.unsplash.com/photo-1524661135-423995f22d0b?auto=format&fit=crop&w=1000&q=80)",

  COMPANY: {
    phones: "+91 9399492962 | +91 7566402780",
    welcome_phone: "+91 9399492962",
    website: "[www.patidarsolarsolutions.com](https://www.patidarsolarsolutions.com)",
    email: "info@patidarsolarsolutions.com",
    gstin: "23ABCDE1234F1Z5", // Replace with your actual GSTIN
    head_office: "Sita Vallabh Market, Khargone, M.P. 451001",

    bank: {
      name: "IDFC FIRST BANK",
      account_name: "MR. YOGESH",
      account_no: "10281557613",
      ifsc: "IDFB0041325",
      swift_code: "IDFBINBBMUM",
      branch: "SARASWATI NAGAR, KHARGONE"
    }
  }
};
```

> **Important:** Replace the placeholder `gstin` value in `CONFIG.COMPANY` with your company's actual GSTIN before production use.

---

## Tech Stack & External Services

- **HTML5 & CSS3** (CSS Grid, Flexbox, Custom Properties, responsive media queries)
- **Vanilla JavaScript (ES6+)**
- **html2canvas** (`1.4.1`) — captures each A4 page DOM node as a high-resolution image
- **jsPDF** (`2.5.1`) — compiles captured pages into a multi-page A4 PDF
- **OpenStreetMap Nominatim API** — geocodes city/address input for live satellite map lookup
- **ArcGIS World Imagery** — renders satellite imagery for the Project Location panel

---

## Troubleshooting

- **PDF export fails on local computer:** Make sure you are running the app via `http://localhost` (e.g., Live Server) or a deployed website, not `file://`, and verify that `logo.png`, `poster.jpg`, `solar1.jpg`, and `solar2.jpg` exist in the same folder.
- **Satellite map does not update:** Live auto-fetch requires an active internet connection and a recognizable city/address. If unavailable, the default satellite map remains active, or you can upload a map screenshot manually.

---

## License

Built for **The Patidar Solar Solutions**, Khargone, Madhya Pradesh. All rights reserved.





