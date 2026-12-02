# Schedule Sync

A shared calendar for up to six people (roommates, friends, a team) that finds the hours you're all free.
It runs in the browser as a single HTML file, with no build step and no account.

**Open it:** https://abhimanyududeja.github.io/schedule-sync/

## What it does

- **Week view**: everyone's schedule side by side, with the time you're all free shaded in.
  Tap a name to show or hide that person. Drag to move or resize; tap empty space to add a block.
  Blocks that overlap for the same person get a warning.
- **Free Together**: every window when everyone shown is awake and free, for a house meeting,
  cleaning day or groceries run, exportable to your calendar.
- **Hours**: hours per job each week against each person's own weekly cap (20h on campus
  for a student visa, 40h for an internship or full-time job, or anything else), a weekly
  minimum for a job if it asks for one, and warnings when a new shift would go over the cap
  or an overnight runs into a morning class.
- **Pay**: each paycheck on its real payday, before and after tax, which job it's from, and the
  real figures from a payslip once you paste or type it in. Paste a whole payslip page and it reads the
  amounts, finds the paycheck and says if it differs from your shifts (only the amounts are kept).
  Set up your own jobs, rates, pay schedule and tax.
  On payday it asks what landed, then sums it up: hours, what you made per hour and how much went to tax.
- **Taxes**: what you've earned and taken home month by month, tax held back, how close you are to
  the Massachusetts $8,000 line and the federal standard deduction, an estimated refund, and a CSV export.
- **Photo / Paste**: read a schedule from a screenshot or pasted text.
- **Job calendars**: subscribe to a shift scheduler's iCal link and shifts appear by themselves.
- **On your home screen**: install it like an app. It opens full screen and works with no internet,
  and a tab left open on an old version reloads itself instead of syncing.

## Sharing

Add everyone under **Settings → People**, then **Start a shared calendar**, copy the invite
link and send it to the people you share with. Changes show up on every device within a few seconds.

Each shared calendar is stored under a long random room code. The database only ever
returns the room whose code a request carries, so one calendar can't read another.
Anyone who has your invite link can see and edit your calendar, so send it only to the
people you're sharing with.

## Using your own Supabase project

Prefer to keep your data in your own database? Create a free Supabase project, run this in
its SQL editor, then use **Settings → Use your own Supabase project instead**.

```sql
create table public.schedules (
  id text primary key,
  data jsonb not null,
  updated_at timestamptz not null default now()
);
alter table public.schedules enable row level security;
create policy room_read on public.schedules for select to anon, authenticated
  using (id = current_setting('request.headers', true)::json->>'x-room');
create policy room_add on public.schedules for insert to anon, authenticated
  with check (id = current_setting('request.headers', true)::json->>'x-room');
create policy room_edit on public.schedules for update to anon, authenticated
  using (id = current_setting('request.headers', true)::json->>'x-room')
  with check (id = current_setting('request.headers', true)::json->>'x-room');
```
