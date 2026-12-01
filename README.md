# Новогодняя почта 🎄
1. supabase.com → New project. SQL Editor → вставить supabase/schema.sql → Run.
2. Authentication → Providers → Email: ВЫКЛЮЧИТЬ "Confirm email".
3. cp .env.local.example .env.local и вставить URL и anon key (Project Settings → API).
4. npm install && npm run dev → http://localhost:3000
5. Деплой: залить в GitHub → vercel.com → Import → добавить те же 2 переменные → Deploy.
