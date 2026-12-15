NIGHTGRAM V5 — Supabase-connected static web app

Files: index.html, app.js, style.css
Deploy: upload these files to a GitHub repository, then import that repository into Vercel. No build command; output directory is the repository root.

Supabase project URL and publishable key are configured in app.js. The publishable key is intended for browser use. Never put a Supabase secret/service_role key in this project.

Expected database:
public.profiles: id (uuid linked to auth.users), username (unique text), display_name, bio, avatar_url, banner_url, status, last_seen, created_at.
public.messages: id, sender_id, receiver_id, content, created_at, read_at.

Expected RLS:
profiles: SELECT allowed for discoverable profiles; INSERT and UPDATE restricted to auth.uid() = id.
messages: SELECT restricted to sender/receiver; INSERT requires auth.uid() = sender_id.
Realtime publication: public.messages is in supabase_realtime.

Note: Supabase email confirmation may require the user to confirm their email before the first session is available. If enabled, configure Auth > URL Configuration with the deployed Vercel URL.
