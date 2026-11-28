# LP Fades

The website for LP Fades, a mobile barber based in Point Loma, San Diego. It covers house-call booking, memberships and team cuts.

The whole site is one file, `index.html`, with no build step. GitHub Pages serves it as is.

## Pages

- `/` is the home page, with the booking card, menu, membership and team panels, TikTok, about and house calls.
- `/#membership` is the LP Members page and sign-up form.
- `/#teams` is the team cuts page, with the lineup-card estimate and the request form.

## Admin

Open `/#admin`, or use the Admin link in the footer, and sign in. From there you can edit services, house-call settings, hours, the schedule, bookings, sign-ups, clients, membership and team pricing, photos, which sections show, and business info.

Admin edits are saved in the browser you make them in. To make them live for everyone:

1. Open **Publish** in admin and press **Copy config**.
2. In `index.html`, replace the JSON between `<script type="application/json" id="lp-config">` and `</script>` with what you copied.
3. Commit and push.

## Photos

Put images in a `photos/` folder in this repo, then add them in admin under **Photos** by path, for example `photos/cut1.jpg`. Photos added by path keep `index.html` small.

## Google Maps

To turn on the "Choose on map" pin picker, create a Google Maps API key with the **Maps JavaScript API** and **Geocoding API** enabled. Restrict the key to this site's web address, then paste it in admin under **Business info**.

## Booking

Clients tap a cut on the site, and Landon's Square booking page opens inside an LP-styled panel on the same page. Each cut can have its own Square link (under **Admin → Services**), so clients land straight on that cut's times. If a cut has no link of its own, the panel opens his main Square booking page. To change the links or the booking mode, go to **Admin → Booking & house calls**.

The "Join LP Members" buttons open a pre-filled email to the business address until a Square subscription link is added in the same admin tab. Team-day requests also go out as a pre-filled email.

The built-in four-step booking card and the open-in-a-new-tab mode are still in the code, kept for a future Square integration. Turn off **Send clients to Square to book** in admin to try it. In that mode, bookings are saved only in the browser that made them.

## Secrets

This is a public static site, so every visitor can read everything in it. Never put API keys or access tokens in `index.html`. A live Square integration would need a small server, such as a Cloudflare Worker, to hold the token.

## Archive

Pieces that were cut or switched off, plus older full snapshots of the site, are in [`archive/`](archive/README.md).
