# Milanas – užduočių sąrašas

## Atlikta

- [x] Vieno puslapio „landing“ šablonas (`index.html`): hero, apie miestą, trys objektai, poraštė.
- [x] Lietuviškas turinys, `lang="lt"`, semantika: `main`, antraštės su `aria-labelledby`, „skip“ nuoroda.
- [x] Stilius ir responsyvus išdėstymas; `prefers-reduced-motion` sumažina animacijas.
- [x] Nuotraukos: `images/milan-1.jpg` … `milan-5.jpg`; jei trūksta, `onerror` → `milan-1.jpg`.
- [x] Išorinės nuorodos: Duomo, YesMilano (Galleria), Castello; socialiniai – YesMilano.
- [x] Naujienlaiškis: FormSubmit – `FORMSUBMIT_EMAIL` `index.html` skripte.
- [x] SEO: meta aprašymas, Open Graph, Twitter kortelė.
- [x] Prieinamumas: fokusas, `aria-*`, kontrastas.

### Dizaino backlog (įgyvendinta)

- [x] **Tipografija:** `clamp()` hero ir sekcijų antraštėms; apie tekstui `max-width: 65ch`; mažesniuose ekranuose sumažintas `letter-spacing` hero; `--section-padding` ir kompaktesni tarpai planšetėje.
- [x] **Viršus:** fiksuota juosta su „Milanas“, inkarais (Skaičiai, Apie, Objektai, Citata, Žemėlapis, Kontaktai), tamsaus režimo mygtukas.
- [x] **Hero:** „Žemiau“ + rodyklė su animacija; vignette (`box-shadow inset`) + radialinis gradientas ant nuotraukos.
- [x] **Kortelės:** Duomo – `card--featured` (2 stulpeliai iš 3 tinklelyje); etiketės (UNESCO, 1867, XV a.); „glass“ (`backdrop-filter`) + rėmelis.
- [x] **Spalvos:** `prefers-color-scheme: dark` + rankinis perjungiklis (`localStorage`); kreminis `--cream` ir pakitusi `--soft-gray`; auksinis mygtukas su gradientu.
- [x] **Nuorodos:** `card-link` – brūkšnio animacija ir `translateX`, be rodyklės `::after`.
- [x] **Poraštė:** socialiniai – SVG ikonėlės, `aria-label` ant nuorodų.
- [x] **Animacijos:** `IntersectionObserver` sekcijoms `.reveal` (sveikinant `prefers-reduced-motion`).
- [x] **Turinys:** statistikos juosta po hero; citata (Giorgio Armani); Google Maps iframe (Piazza del Duomo).
- [x] **Šriftai:** `system-ui` ir sisteminiai pakaitalai prie Montserrat / Playfair.

## Ką dar pats užbaik (ne hostingas)

- [ ] **Nuotraukos:** į `images/` įdėti bent `milan-1.jpg`; kitus failus arba kopijas (`milan-2` … `milan-5`).
- [ ] **Prenumerata:** nustatyti `FORMSUBMIT_EMAIL` ir patvirtinti FormSubmit.
- [ ] **Dalijimasis:** kai bus domenas, `og:image` pakeisti į **pilną** URL.

## Ne šioje užduotyje

- [ ] **Hostingas / serveris**

---
*Atnaujinta: 2026-04-14*
