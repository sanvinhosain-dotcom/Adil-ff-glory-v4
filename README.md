# TYNEX GLORY Web Panel

## Run

```bash
pip install -r requirements.txt
python app.py
```

## Portals
- User portal: `/` — Sign Up / Log In; personal dashboard at `/app`.
- Admin portal: `/admin` — separate admin login; admin dashboard at `/dashboard`.

## Initial admin access
- Username: `MrTripleR`
- Temporary password: `MrTripleR`
- Admin email on file: `mryaminboss@gmail.com`

**Important:** Change the temporary admin password immediately after deployment using the Admin Credentials section in the admin dashboard. Use HTTPS in production. User accounts are stored in `data/users.json`; admin credentials are stored in `data/admin_auth.json`.

User passwords are SHA-256 hashed before storage. Session cookies are HTTP-only and secure when the site is served over HTTPS. Do not expose the admin login credentials publicly.


## User credits & coupons
- New users start with **0 credits**. Launching a guild costs **1 credit for up to 4 bots** (one full squad).
- Users add credits in **Coupons → Redeem** (user panel). Each coupon works once.
- Admin: open the **Coupons** tab in the admin dashboard to
  - generate codes (`TYNEX-XXXXXXXX`),
  - upload a `.txt` file of codes (one per line, optional `CODE,50` for custom credits),
  - see used/unused coupons, add/remove credits for any user,
  - set the Buy-credits link and a notice shown to users.
- Data files: `data/users.json`, `data/coupons.json`, `data/site.json`. If a launch fails, the credits are refunded automatically.

## Branding (admin)
Dashboard → menu (top right) → **Website Branding**: change the website name, tagline, logo (PNG/JPG/WEBP ≤ 600 KB) and theme color. Saved in `data/site.json`; logos go to `src/web/assets/uploads/`. Theme lives in `src/web/assets/theme.css` + `brand.js`.

## Admin tools (new)
- **Website Branding**: name, tagline, logo, theme color, footer text, support link, **Maintenance mode** (blocks logged-in users, admin still works).
- **Admin Credentials**: change admin username / email / password (other admin sessions are logged out after a password change).
- **Coupons & Users → 🔑 Password**: reset any user's password (min 8 chars).
- Sign-in page has a small **Admin Panel** link that opens `/admin`. No password is stored in the page any more.
