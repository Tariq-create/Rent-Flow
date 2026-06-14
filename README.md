# RentFlow

Property rent management app — React + Vite + Tailwind CSS.

## Run locally

```bash
npm install
npm run dev
```

Open **http://localhost:5173** in the browser.

Production build:

```bash
npm run build
npm run preview
```

## Routes (simple — no auth/guards yet)

| URL | Page |
|-----|------|
| `/` | → `/dashboard` |
| `/dashboard` | Dashboard |
| `/properties` | Properties |
| `/payments` | Payments |
| `/managers` | Managers |
| `/tenants` | Tenants |

**Nayi page:** `App.jsx` me ek `<Route>` add karo + `navLinks.js` me link.

## Project structure (easy to edit)

| Folder / file | What to change |
|---------------|----------------|
| `src/App.jsx` | Routes (seedha likhe hue) |
| `src/config/navLinks.js` | Sidebar links only |
| `src/data/mockData.js` | Properties, tenants, rent records, managers |
| `src/components/ui/index.jsx` | Buttons, cards, badges — shared Tailwind styles |
| `src/components/dashboard/` | Home page |
| `src/components/properties/` | Properties page |
| `src/components/payments/` | Payment approval |
| `src/components/tenants/` | Tenant list |
| `src/components/managers/` | Manager accounting |
| `src/index.css` | Page background (`.app-bg`) |
| `tailwind.config.js` | Colors, animations |

## Working features

- **Dashboard** — metrics update when you approve payments
- **Payments** — Approve / Reject (syncs with dashboard)
- **localStorage** — payment status is saved in the browser (`rentflow-records`)

Reset demo data: open DevTools → Application → Local Storage → delete `rentflow-records`, then refresh.

## Tailwind tips

- Most styling is plain `className="..."` on components — no magic CSS files
- Cards use: `bg-white rounded-2xl border border-slate-200 shadow-sm`
- Primary button: `bg-indigo-600 text-white hover:bg-indigo-700`
- Change brand color: search `indigo` and replace with `blue`, `violet`, etc.

## Next steps (your upgrades)

1. Connect a real backend (Firebase / Supabase / your API)
2. Replace `mockData.js` with API calls in `AppContext.jsx`
3. Add forms to create properties and tenants
4. Upload real payment proof images
