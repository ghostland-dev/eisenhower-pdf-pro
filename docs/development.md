# Development

```bash
git clone https://github.com/ghostland-dev/eisenhower-pdf-pro.git
cd eisenhower-pdf-pro
npm install
npm run dev
```

Open http://localhost:8080.

| Command | Purpose |
|---------|---------|
| `npm run dev` | Development server |
| `npm run build` | Production build in `dist/` |
| `npm run lint` | ESLint |

## Code map

| File | Role |
|------|------|
| `src/components/EisenhowerMatrix.tsx` | State, saving and actions |
| `src/components/TaskInput.tsx` | Form, checked with Zod |
| `src/lib/storage.ts` | Reading and writing the local storage |
| `src/lib/pdfGenerator.ts` | PDF layout with jsPDF |
| `supabase/functions/break-down-task/` | AI task breakdown |

## AI task breakdown

This part is optional and needs a [Supabase](https://supabase.com/) project.

1. Copy `.env.example` to `.env` and set `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`.
2. Deploy the function: `supabase functions deploy break-down-task`.
3. Set the key of its AI gateway: `supabase secrets set LOVABLE_API_KEY=...`.

Without these settings the button is hidden and the rest of the application works as usual.
