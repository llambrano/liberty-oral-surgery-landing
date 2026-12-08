# Liberty Oral Surgery — Teeth in a Day Landing Page (review draft)

Redesign of libertyoralsurgery.com/teeth-in-a-day-spokane-wa-post-falls-id/ in the same style as the wisdom teeth page.

Open `index.html` in a browser. Single static page, no build step.

## Review mode
- Light yellow = needs input from Kali or Bryan. Each yellow tag (Q1–Q19) links to the question list at the bottom of the page.
- "Hide review notes" button (bottom left) shows the clean version. `index.html?clean=1` opens it clean.
- `review-desktop.png`, `review-mobile.png` and `clean-desktop.png` are full-page screenshots for email.

## Assets
- `assets/liberty-oral-surgery-logo.svg`, `assets/liberty-oral-surgery-icon.png`, `assets/dr-mclelland-consult.jpg` — same as the wisdom teeth page
- `assets/teeth-in-a-day-senior-patient.jpg` — licensed Freepik/Magnific premium stock photo (ID 420107957), hero image; Liberty logo added to the scrubs (stock model, not Liberty staff). Original without logo: ID 420107957
- `assets/kathleen-before-after.jpg`, `assets/donna-testimonial.jpg`, `assets/implants-video-poster.jpg` — temporary frames taken from the current page; replace with the original images or YouTube embeds (Q8)

## Before launch
- All questions answered (Bryan Q1–Q13, Q17; Kali Q14–Q16, Dec 2, 2026). Page is launch-ready; review markers removed. Dec 7: Kali card removed (she will not handle incoming calls). Ask Liberty for the official AAAHC seal file to replace the text badge if wanted.
- Wire the candidacy form to Nelva / Sublogic (see `TODO` in the script)
- Phone: (509) 822-2774 (new-patient line, confirmed by Kali)
- Review figures (Nov 19, 2026): 1,051 Google reviews, 4.8 Spokane Valley / 4.9 Post Falls. Nov 24, 2026 pull: 71 reviews mention implants or dentures; quotes from Shanna S., Mike A. and Kathleen T. (public Google reviews, all full-arch). Videos: 4 Liberty YouTube patient stories checked against their transcripts as full-arch / All-on-4 / Teeth in a Day (Dec 1, 2026). Refresh by hand about every 6 months
- Decide on indexing: the current page is set to noindex (fine for paid ads only)

## Ad links (one campaign per region)
- Spokane Valley ads: `.../teeth-in-a-day/?office=spokane-valley&utm_source=...&utm_campaign=...`
- Post Falls ads: `.../teeth-in-a-day/?office=post-falls&utm_source=...&utm_campaign=...`
The form has no office question; `office` and any utm_source / utm_medium / utm_campaign / utm_content values are sent as hidden fields with the lead. Contact step asks first name, last name, phone, email (all required).
