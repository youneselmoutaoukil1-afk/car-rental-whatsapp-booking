# Car rental website with WhatsApp booking

A fast, mobile-first website for small car rental agencies. The customer picks a car, dates and a pick-up place (airport, hotel or office), sees the total price, and sends a ready booking request straight to the agency's WhatsApp. No backend, no database, no online payment.

**Live demo:** https://youneselmoutaoukil1-afk.github.io/car-rental-whatsapp-booking/

![Preview](docs/preview.jpg)

## Features

- Search bar with pick-up place, dates and times, and an optional different return place
- Fleet cards with specs and the total price for the selected period
- Price calculation with extras (child seat, extra driver, insurance), delivery fees and a long-rental discount
- Booking panel that opens WhatsApp with a clean, pre-filled message (car, dates, places, name, phone, flight number)
- French / English switch, rental conditions, FAQ and contact footer
- Works on phones, tablets and desktop; light and dark mode

![Booking flow](docs/booking.jpg)

## Reuse it for another agency

Everything an agency needs to change sits in one `CONFIG` block at the top of the script in `index.html`:

```js
const CONFIG = {
  name: "Alizé Car",
  whatsapp: "212600000000",   // international format, no +
  locations: [ ["Aéroport Essaouira-Mogador", "Essaouira-Mogador Airport", 0], ... ],
  extras:    [ ["Siège bébé", "Child seat", 30], ... ],
  cars:      [ ["Dacia Logan", "eco", "M", "diesel", 5, 3, 250, "img/logan.webp"], ... ]
};
```

Change the name, WhatsApp number, places, prices and photos, and the site is ready to deploy on GitHub Pages or Netlify.

## Tech

HTML5 · CSS3 · vanilla JavaScript · no framework, no build step.

## Notes

"Alizé Car" is a fictional agency used for the demo. Car photos are manufacturer images used for illustration only; replace them with the agency's own photos in production.

---

Made by [Youness El Moutaouakkil](https://github.com/youneselmoutaoukil1-afk) — Génie Informatique student at EST Essaouira.
