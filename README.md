# Taller de bicis

App web instalable (PWA) para llevar el mantenimiento de tus bicis: tareas con intervalos por tiempo, historial de trabajos y avisos de lo que está vencido o toca pronto. Los datos se guardan en Supabase y se sincronizan entre el móvil y los PCs con tu email y contraseña. Funciona sin conexión y sube los cambios al volver.

- `index.html`: toda la app.
- `config.js`: URL y clave pública (publishable) de Supabase.
- `sw.js`: modo sin conexión.
- `vendor/supabase.js`: @supabase/supabase-js 2.120.0 (MIT).

## Base de datos (Supabase, SQL Editor)

```sql
create table public.items (
  user_id uuid not null default auth.uid() references auth.users on delete cascade,
  kind text not null check (kind in ('bikes','tasks','logs')),
  id text not null,
  data jsonb not null,
  updated_at timestamptz not null default now(),
  primary key (user_id, kind, id)
);
alter table public.items enable row level security;
create policy "solo mis datos" on public.items for all to authenticated
  using (auth.uid() = user_id) with check (auth.uid() = user_id);
grant select, insert, update, delete on public.items to authenticated;
```
