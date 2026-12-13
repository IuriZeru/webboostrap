# webboostrap — Rent Car (Bootstrap 5.3.3)

Versiunea cu **Bootstrap 5** a proiectului `Rent-Car`. Structura este gândită simplu, cu clase standard Bootstrap ca să fie ușor de înțeles și modificat.

## Pagini incluse

- **`index.html`** — Pagina principală (Hero + formular de rezervare, Popular Vehicles, Why Choose Us, Facts In Numbers, Download App, Footer).
- **`vehicles.html`** — Catalogul complet cu cele 14 mașini și filtrare pe categorii (`All`, `Sedan`, `Cabriolet`, `Pickup`, `SUV`, `Minivan`).
- **`details.html`** — Pagina de detalii pentru fiecare mașină (`details.html?car=mercedes-sedan` etc.), specificații tehnice, echipamente și secțiunea „Other cars”.
- **`about.html`** — Pagina „About Us” (avantaje, statistici `20k+ / 540+ / 25+`, secțiunea „Unlock unforgettable memories”, banner aplicație mobilă, recenzii clienți, CTA).
- **`contact.html`** — Pagina „Contact Us” cu datele de contact și formular interactiv.

## Clase Bootstrap folosite cel mai des

- `container`, `row`, `col-*`, `row-cols-1 row-cols-md-3 g-4` — Grid responsive (1 coloană pe telefon, 3 pe desktop).
- `navbar navbar-expand-lg` — Meniu responsive cu buton burger pe mobil.
- `card`, `rounded-4`, `p-3`, `p-4` — Carduri cu colțuri rotunjite și spațiere.
- `d-flex`, `justify-content-between`, `align-items-center`, `gap-3` — Aliniere rapidă fără CSS complicat.
- `style.css` — Conține doar culorile de brand (`.bg-brand`, `.text-brand`, `.btn-brand`, `.btn-orange`) și dimensiunile imaginilor.
