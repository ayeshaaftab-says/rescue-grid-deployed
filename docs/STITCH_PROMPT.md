# Google Stitch prompt — RescueGrid by TheResque

Paste the prompt below at https://stitch.withgoogle.com, generate, then share the project link or save a screenshot as `docs/evidence/stitch.png`.

---

Design three screens for **RescueGrid**, an AI command centre for flood rescue in Punjab, Pakistan. Calm, high-contrast "operations room" style, readable under stress, English with Urdu (right-to-left) secondary text.

Palette: ink `#111827` (text, top bar), slate `#374151`, muted grey `#6B7280`, lines `#E5E7EB`, white `#FFFFFF` cards on a light grey `#F3F4F6` canvas, signal orange `#D9480F` (primary buttons, alerts), water blue `#1C64F2` (flood area on maps). Priority colours: P1 red `#C92A2A`, P2 orange `#E8590C`, P3 amber `#F08C00`, P4 green `#2B8A3E`. Font: Inter or a similar clean sans-serif; Noto Nastaliq Urdu for Urdu text.

**Screen 1: Command dashboard (desktop, 1440 px wide).**
- Top bar: "RescueGrid" wordmark, hazard chip "River flood · live", a plan-version badge ("Plan v3", briefly highlighted when it changes), a "Satellite confirmed" status chip, a "Reset demo" text button.
- Left two-thirds: a map of the Sutlej river near Kasur with the flood extent as translucent blue, a buildings-at-risk heat grid in soft orange, numbered priority pins (1, 2, 3…) coloured by priority, team markers (boat and road icons), solid lines for road routes and dashed lines for boat routes.
- Right third: a ranked incident list. Each card: rank number, priority colour bar, one-line English summary with the Urdu summary below, people count, vulnerable tags (child, elderly, pregnant), "Satellite confirmed" badge, assigned team and ETA. The top card is expanded and shows the report photo and a one-line "why this rank" explanation in English and Urdu.
- Bottom of the list: a large orange **Dispatch** button and a secondary **Generate sitrep** button.

**Screen 2: Report page (phone, 390 px wide).**
- Title "Report an emergency / ہنگامی اطلاع دیں".
- A very large round orange microphone button in the centre, labelled "Tap and speak (Urdu or English)", with a small "use voice note instead" link under it.
- A "Add photo" button with a camera icon.
- A location row with a pin icon: "Using your GPS location", a small map preview, and "Move pin" if GPS is missing.
- A text box "Or type what is happening" and a full-width **Send** button.

**Screen 3: Crew page (phone, 390 px wide).**
- Header: "Boat-2 · capacity 8", current status chip.
- An ordered list of stops: stop number, priority colour, one-line summary, people count, ETA in minutes, "boat" or "road" leg tag.
- Each stop has a large **Navigate** button (opens Google Maps).
- A sticky bottom bar with three big status buttons: **En route**, **On scene**, **Done**.
- A small banner "Plan updated just now" when the stop order changes.
