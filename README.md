
# Claims Insights (Next.js + Mock Data + Azure SQL optional)

A submission-ready demo that runs **without any data**. It shows:
- Next.js 14 App Router UI
- API Routes (Node) for claims list + create
- **Mock mode**: auto-generates ~30 random claims
- Optional Azure SQL connectivity via `mssql`
- Adobe Analytics hook via `window.alloy` if Launch is present

## Run (no DB needed)
```bash
npm install
npm run dev
```
Open http://localhost:3000 and demo.

## Optional: Azure SQL
Run `sql/schema.sql` and set `.env.local` values, then restart.

### Mock mode (no data required)
- API serves **30 random demo claims** and accepts new ones in-memory.
- Includes a **bar chart** of counts and amounts by status.
