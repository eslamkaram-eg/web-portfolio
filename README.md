# Portfolio page

One static page that lists what I build: three Arabic web apps, four developer tools, and two Semrush certificates.

Live: https://jamesronaldo4711-pixel.github.io/web-portfolio/

## What is on it

**Apps**
- Fatoura Invoice Studio — Arabic invoicing and quotations in the browser, data stays local.
- Mawid Booking — booking flow for clinics and salons in Arabic.
- Dokkan Catalog — product catalog that sends the order to WhatsApp.

**Tools**
- Subtitle toolkit — shift, split, merge, RTL marks, convert and check SRT/VTT files.
- Arabic text cleaner — fixes mixed-direction text, invisible characters and stray spacing.
- Page audit — Node CLI that reports missing labels, empty links, images without alt, heading order and og tags.
- Invoice reminders — reads a CSV of invoices and writes the reminder messages for the ones that are late.

## How to view

Open `index.html` in a browser. No build step, no dependencies, no network calls except the certificate links.

## Notes

- Written as one HTML file with inline CSS so it works from any static host.
- Latin titles inside Arabic text are wrapped in `<bdi>` so the direction of the line does not break.
- Colours and type are set with CSS variables at the top of the file.
