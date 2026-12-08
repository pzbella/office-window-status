# Office Window Status Board

A lightweight, iOS 15–compatible status display for Patrick's office window (an old iPad mini 4).

- `index.html` — the display. Open this URL full-screen on the iPad (Add to Home Screen).
- `status.json` — the live data (current status, today's schedule, settings, photos). Updated automatically from Patrick's Outlook calendar and by manual overrides.

The page re-reads `status.json` once a minute and shows the right status for the current time. No app install, no login — it just loads.

Statuses: Come on in · In a meeting · On a shoot · The studio · WFH · Out & about · Probably at lunch · Go home! · Out.

Built with Claude. Design: SE Film + Photo (Fraunces / Inter, slate–cobalt–coral).
