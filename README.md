# AGM Online Owner Dashboard (`agm-online-owner-dashboard`)

Standalone Cloud Owner Command Center & Real-Time Showroom Analytics application — **Powered by Alif Growth Media**.

## Key Capabilities
- **Live Revenue & GST Telemetry**: Real-time today's sales, lifetime revenue, CGST/SGST/IGST breakdown (Sept 2025/2026 `5%` <= Rs 2,500 / `18%` > Rs 2,500), stock valuation, and VIP customer count.
- **30-Day AI Revenue Forecast**: Linear-regression trendline and stock-out prediction queue.
- **Remote Retail Operations Audit**: Monitor Sales Returns & Credit Notes (`CN-...`), Supplier Purchase GRNs, Cashier Shift Z-Reports, and Tailoring Alterations remotely.
- **1-Click GSTR-1 JSON & GST CSV Export**: Download accountant-ready B2CS/HSN GSTR-1 JSON and CSV ledgers from any device.
- **Active-Active Dual Cloud PostgreSQL**: Connects directly to **Neon Primary (`PRIMARY_DATABASE_URL`)** + **Supabase Secondary (`SECONDARY_DATABASE_URL`)** with 1-click Mirror & Excess Archive controls.

## Environment Variables (Vercel)
- `PRIMARY_DATABASE_URL` — Neon Pooled PostgreSQL connection string
- `SECONDARY_DATABASE_URL` — Supabase Transaction Pooler PostgreSQL connection string
- `OWNER_PIN` — Owner unlock PIN (default `1947`)
