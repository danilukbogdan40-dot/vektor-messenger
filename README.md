# Vektor — веб-месенджер (Next.js + Supabase)

## Локальний запуск

1. Створіть проєкт на https://supabase.com.
2. У SQL Editor виконайте весь файл `supabase/schema.sql` (таблиці, RLS, RPC, Storage, Realtime).
3. Authentication → Providers → Email: для швидкого тесту вимкніть "Confirm email".
4. Скопіюйте `.env.example` у `.env.local` і вставте значення з Project Settings → API.
5. `npm install && npm run dev`, відкрийте http://localhost:3000.

## Деплой на Vercel

1. Завантажте репозиторій на GitHub і імпортуйте його у Vercel (Framework: Next.js).
2. Додайте змінні середовища: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`.
3. Deploy.
4. У Supabase: Authentication → URL Configuration → Site URL вкажіть адресу Vercel-домену.

## Змінні .env

| Змінна | Опис |
| --- | --- |
| NEXT_PUBLIC_SUPABASE_URL | URL проєкту Supabase |
| NEXT_PUBLIC_SUPABASE_ANON_KEY | Публічний anon-ключ (доступ обмежено політиками RLS) |
