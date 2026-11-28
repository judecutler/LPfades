# Archive: parked and discarded pieces

This folder keeps pieces of the LP Fades site that were cut or switched off while prototyping, so they can be brought back. The newest entries are at the top.

Full snapshots of `index.html` sit next to this file. To look at one, open it in a browser. To bring one back, copy the parts you need into the live `index.html`.

| Snapshot | What it is |
|---|---|
| `2026-11-27-square-new-tab.html` | The site just before the in-site Square booking panel. Picking a cut sends clients to Square in a new tab. |
| `2026-11-27-six-services-studio.html` | Earlier version with six services, the studio/house-call switch, and no Square connection. |

---

## Still in `index.html`, switched off

These are not deleted. They can be turned back on without touching code.

### Built-in booking card (four steps)
- **What it does:** clients pick a service, a date and a time, then enter their details, all inside the LP card. It handles:
  - availability from the site's own hours, with blocked times and a travel buffer;
  - the house-call address, with "Use my location" and a Google Maps pin picker;
  - the "Join LP Members" checkbox at checkout, which switches the cut to member pricing;
  - a confirmation ticket, plus a "join after booking" offer.
- **Why it's parked:** it saves bookings only in the visitor's browser, so nothing reaches Landon.
- **How to bring it back:** Admin → Booking & house calls → How clients book → *Built-in booking card*.
- **Future use:** this is the interface to connect to the Square Bookings API, described in the next section.

### Square booking in a new tab
- **What it does:** clients pick a cut on the site, then tap a button that opens Square in a new tab.
- **Why it's parked:** the cut choice didn't carry over, so clients picked it twice.
- **How to bring it back:** Admin → Booking & house calls → *Square, in a new tab*.

### Studio appointments
- **What it does:** a switch on the booking card between "House call" and "Studio", with a studio address.
- **Why it's parked:** LP Fades is house calls only for now.
- **How to bring it back:** Admin → Booking & house calls → *Also offer studio appointments*, then add the address under Business info.

### Illustrated fade examples
- **What it is:** four drawn profiles (Low taper, Mid skin fade, High fade, Burst fade) for the "Fresh from the chair" section.
- **Why it's parked:** real photos should go there instead.
- **How to bring it back:** Admin → Photos → tick **Show** on any of them.

### Admin lists that only fill in built-in booking mode
These tabs show only what was saved in the current browser, and they stay empty while clients book through Square:
- Bookings
- Sign-ups
- Clients
- Schedule
- Hours

---

## Square API integration (planned)

This would keep the built-in card with live Square availability. Bookings would land in Square.

- **What it needs:** the site stays static on GitHub. A small free server (a Cloudflare Worker) holds the Square access token and passes these requests through:
  - search availability;
  - create a customer;
  - create a booking.
- **Square plan:** buyer-level bookings work on the free Square Appointments plan.
- **Things to test first:**
  - Bookings created through the API may show up as pending requests that Landon has to accept.
  - Whether the client's address carries into a customer-location booking. If it doesn't, put it in the booking notes.
- **Never put the access token in this repo.** The site is public.

---

## Removed content

### Original six-service menu
These were the sample prices. The snapshot `2026-11-27-six-services-studio.html` has the full data.

| Service | Minutes | Price | Description |
|---|---|---|---|
| Signature fade | 45 | $45 | Skin, low, mid or high, blended to your head shape and finished with a razor line-up. |
| Skin fade + beard | 60 | $60 | The signature fade plus a sculpted beard with a hot towel and straight-razor edges. |
| Taper & line-up | 30 | $35 | Clean taper at the temples and neckline. The quick refresh between full cuts. |
| Beard sculpt | 30 | $30 | Shape, fade and line the beard. Hot towel, oil and balm finish. |
| Kids cut | 30 | $30 | Ages 12 and under. Any fade or classic cut, done patiently. |
| The LP Experience | 90 | $95 | Cut, beard, hot towel facial and scalp treatment. The full ninety minutes. |

### First-version copy (studio barber, before house calls)
- **Hero headline:** "Precision fades, one chair, your full attention."
- **Hero intro:** "Skin fades, tapers and beard work from a private studio chair. Pick a service and a time, and you're booked in under a minute."
- **About heading:** "A studio built around one chair"
- **About text:** "LP Fades started with clippers, a camera and a simple rule: every client leaves looking like the best version of themselves. No rush, no shared waiting room, no assembly line. You'll see the work on the feed first, then in the mirror. Each appointment is blocked out in full, so the blend gets the time it needs and the line-up comes out sharp."
- **Chair two, first version:** "LP Fades is growing. We're looking for a barber who cares about the details as much as we do." Requirements: licensed, with a portfolio of fades; comfortable on camera for content days; commission or booth rent, their choice.

### Sample details that were replaced
- **Studio address:** 1428 Gilded Ave, Suite 2, Los Angeles, CA 90012. Replaced by Point Loma, San Diego.
- **Hours:** Tuesday–Friday 10 AM–7 PM (Friday until 8 PM), Saturday 9 AM–5 PM. Replaced by after-school hours.
- **Sample social handles:** @lpfades on Instagram, TikTok and YouTube. Replaced by @road.2.urus on TikTok.
- **Sample email:** hello@lpfades.com. Replaced by lproadtourus@gmail.com.
