# 3D Dormitory Food Map · VNU-HCM Dormitory Zone B

An interactive 3D map combined with a search, discovery, and community review platform for food stalls at Dormitory Zone B – Vietnam National University, Ho Chi Minh City (VNU-HCM).

🌐 **Live Website:** [Open the VNU-HCM Dorm Zone B Food Map](https://tr-ki.github.io/KTX/)

---

## 🌟 Key Features

### 1. Satellite-Accurate 3D Campus Map
- **Accurate 3D Modeling**: Recreates building clusters across Zone B (`B01–B05`), Zone BA (`BA1–BA5`), Zone C (`C01–C06`), Zone D (`D01–D06`), Zone E (`E01–E04`), the central roundabout, and the Main Gate.
- **Intuitive Controls**: Orbit (left click / 1 finger), zoom (scroll / pinch), pan (right click), and click/tap any building to inspect the food stalls currently operating there.
- **Flexible Graphics Mode**: Toggle high-detail graphics (sunlight shadows, trees, bicycles, stone benches, flower beds, drifting clouds).

### 2. Food Discovery & Search
- **Smart Search**: Quickly search by dish name, shop name, or building code (e.g., `cơm tấm`, `B01`, `E02`).
- **Category Filters**: Filter by Main Dishes, Breakfast, Drinks, Snacks, and Other with modern Remix Icon vector icons.
- **Informative Dish Cards**: Displays how many buildings serve the item, average rating score, and review count.
- **Detailed Shop Info**: Opening/closing hours with live status indicators (🟢 Open / 🔴 Closed), reference pricing, and location notes (lobby, floor, counter number).

### 3. Community Ratings & Reviews
- **Flexible Star Ratings**: Rate from 1 to 5 stars (with half-star display support) and short comments up to 200 characters.
- **Rating Breakdown**: Visual percentage bars for each star tier (1★–5★) and filtering comments by star rating.
- **Security & Privacy**: Reviews are stored in Supabase with Row Level Security (RLS) — anyone can read reviews, while users can only edit or delete their own.
- **Undo Delete**: One-click Undo right after deleting a review.

### 4. For Shop Owners (Shop & Menu Management)
- **Add New Shops**: Shop owners or students can submit food stalls to the campus map.
- **Multi-Building Selection**: Easily mark all buildings a shop serves across Zones B, BA, C, D, and E.
- **Menu Photos Upload**: Upload up to 5 menu images (`JPG`, `PNG`, `WebP`, max 5 MB each) directly to the Supabase Storage bucket `ktx-menu-photos`.
- **Bulk Import (Excel / CSV)**:
  - Download a standard CSV template.
  - Upload `.csv`, `.xls`, or `.xlsx` spreadsheets.
  - Preview table highlights invalid rows, lets you edit cells inline, or exclude all invalid rows in one click.
  - Limit of 20 shops per account, enforced both in the UI and via a Supabase database trigger.

### 5. Passwordless Magic Link Login (OTP)
- Sign in securely via a one-time link sent to your email — **no password required**.
- Automatically syncs and migrates legacy LocalStorage data to your Supabase account after login, with duplicate checks to avoid re-creating already migrated shops.
- Account dialog to view the number of submitted shops and sign out safely.

---

## 🛠️ Tech Stack

| Layer | Technology | Details |
| :--- | :--- | :--- |
| **UI & 3D App** | HTML5, CSS3, Vanilla JavaScript (ES Modules) | Single-page architecture (`tuff.html`), dark glassmorphism theme |
| **3D Engine** | [Three.js r160](https://threejs.org/) | `OrbitControls`, `CSS2DRenderer`, `MeshStandardMaterial`, `DirectionalLight` shadows |
| **Typography** | [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) | Google Fonts with Vietnamese glyph support |
| **Icons** | [Remix Icon v4.2.0](https://remixicon.com/) | Consistent vector icon system via CDN |
| **Spreadsheets** | [SheetJS (xlsx 0.18.5)](https://docs.sheetjs.com/) | Client-side CSV/Excel parsing for Bulk Import |
| **Backend & Database** | [Supabase](https://supabase.com/) | PostgreSQL, Row Level Security (RLS), Supabase Storage |
| **CI/CD & Hosting** | GitHub Pages & GitHub Actions | Automated database migrations and static site deployment |

---

## 📁 Project Structure

```text
TrKien-KTX/
├── .github/
│   └── workflows/
│       └── deploy.yml            # CI/CD pipeline for Supabase migrations & GitHub Pages
├── supabase/
│   ├── config.toml               # Local Supabase project configuration
│   └── migrations/
│       ├── 202611190001_init_ktx.sql           # Schema, storage bucket & RLS policies
│       ├── 202611190002_add_shared_ratings.sql # Shared community ratings table
│       └── 202611200001_harden_shops.sql       # Database-side shop limits & rules
├── index.html                    # Local redirect page handling Supabase callback tokens
├── tuff.html                     # Single-file app source (deployed as index.html on Pages)
└── readme.md                     # Project documentation
```

---

## 🚀 Local Development

Since the app is a pure Single Page Application using ES Modules, you can serve it with any local HTTP server:

### 1. Using Python
```bash
python -m http.server 8080
```
Open `http://localhost:8080` (or `http://localhost:8080/tuff.html`).

### 2. Using Node.js (`npx serve`)
```bash
npx serve .
```

### 3. Using VS Code Live Server
Open `tuff.html` in VS Code, right-click, and select **Open with Live Server**.

---

## 🔐 Authentication & Supabase Configuration

### Redirect URLs in Supabase
To ensure Magic Links redirect to GitHub Pages rather than `localhost` or test URLs:
1. Open the [Supabase Dashboard](https://supabase.com/dashboard).
2. Select the KTX project (`fbwvypwbrpgpgcgryjbs`).
3. Go to **Authentication → URL Configuration**:
   - **Site URL**: `https://tr-ki.github.io/KTX/`
   - **Redirect URLs (Allow list)**: Add:
     - `https://tr-ki.github.io/KTX/**`
     - `https://tr-ki.github.io/KTX/`
4. Click **Save changes**.

### GitHub Actions Secrets
To run database migrations and deploy GitHub Pages automatically on push to `main`, configure these secrets in **Repository Settings → Secrets and variables → Actions**:
- `SUPABASE_ACCESS_TOKEN`: Supabase CLI access token.
- `SUPABASE_DB_PASSWORD`: PostgreSQL database password.
- `SUPABASE_PROJECT_REF`: Project reference ID (`fbwvypwbrpgpgcgryjbs`).

---

## 👥 Contributing & License

Built to support the student community at VNU-HCM Dormitory Zone B. Contributions, bug reports, and feature suggestions are welcome via GitHub Issues and Pull Requests!
