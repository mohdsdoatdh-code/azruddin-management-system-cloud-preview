Azruddin Management System — Cloud Preview v1.1

Preview package files (upload these three files to the ROOT of a SEPARATE GitHub Pages preview repository):
- index.html
- sw.js
- manifest.json

This build uses Supabase Authentication (email + password) and the new Supabase project. It requires an active SDO profile in public.profiles. No service-role key is included.

Cloud state is stored in public.app_state_chunks. The build reads records in pages and writes in batches. Consumer, payment, and payment-day chunks use separate section names to avoid the database's unique section/month/chunk constraint.

TEST WITH DUMMY RECORDS ONLY. Do not upload actual consumer/payment records until access policies, backups, multi-device behaviour, and concurrent editing are verified.

Use the Admin account already created in Supabase Auth. The account must have an active profiles row with role='sdo'. The app is Admin-only; it does not create JE accounts.

Keep the existing Version 22 deployment untouched. Do not publish service-role or secret keys.
