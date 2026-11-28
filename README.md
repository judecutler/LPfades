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

## Prototype limits

Bookings, member sign-ups and team requests are stored only in the browser of the person who made them. Nothing reaches Landon yet. The plan is to connect a booking platform that handles payments, the shared calendar and the client database.
