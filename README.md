# Events by Dudes — starter web project

A responsive website starter for Events by Dudes (Hosur), using a black + neon violet theme.

## Files
- `index.html` — customer-facing home page
- `booking.html` — booking enquiry form and 25% advance estimate
- `admin.html` — local browser-only admin preview (not secure / not shared)
- `assets/css/style.css` — responsive design
- `assets/js/` — browser demo behaviour
- `supabase/schema.sql` — starter database schema for later Supabase setup

## Preview
Open `index.html` in a browser, or publish the repository with a static hosting service.

## Important current limitations
This is a front-end starter/demo. Booking enquiries and package edits use the browser's `localStorage`, so they are visible only in the same browser/device and can be cleared by the user. There is no real admin authentication, shared database, WhatsApp notification, payment gateway, email/SMS, calendar sync, or live availability check yet. The admin page must not be treated as secure or published as a real admin system.

## Next production steps
1. Create a Supabase project.
2. Run `supabase/schema.sql` in Supabase SQL Editor.
3. Configure Supabase Auth for admin users and Row Level Security policies.
4. Connect the customer booking form and admin dashboard to Supabase using only the public anon/publishable key in client code. Never expose the service-role key.
5. Deploy the static site (for example, Cloudflare Pages) and test on mobile and desktop.
6. Add payment provider only after merchant eligibility/KYC is confirmed. The current form only estimates 25% advance; it does not collect money.
