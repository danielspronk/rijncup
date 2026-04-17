# Dynaplus Rijncup Website

Statische single-page website voor het Dynaplus Rijncup wielrenklassement.

## Deployment (Vercel)

1. Push deze map naar een GitHub repository
2. Verbind de repo met Vercel (vercel.com)
3. Vercel detecteert automatisch dat het een statische site is
4. Custom domain `rijncupklassement.nl` instellen via Vercel dashboard

## Content updaten

### Wedstrijden aanpassen
Open `index.html` en zoek naar `SECTION: WEDSTRIJDEN`. Kopieer een `<article class="race-card">` blok om een wedstrijd toe te voegen, of pas de bestaande aan.

### Klassement / Google Sheets
1. Maak een Google Sheet met de klassementstand
2. Ga naar Bestand > Publiceren op het web > Insluiten
3. Kopieer de embed URL
4. Open `index.html`, zoek naar `GOOGLE SHEETS EMBED`
5. Verwijder het placeholder blok en uncomment het iframe blok
6. Vervang `JOUW_GOOGLE_SHEETS_PUBLISHED_URL` met je URL

### Excel download
Vervang het bestand `assets/downloads/klassement.xlsx` en uncomment de download-knop in de klassement sectie.

### Logo
Vervang `assets/images/logo-purple.png` met je eigen logo.

## Technologie

- Pure HTML/CSS/JavaScript (geen frameworks, geen build step)
- Google Fonts: Nunito Sans + Inter
- Responsive design (mobiel, tablet, desktop)
- CSS scroll-reveal animaties
- WCAG 2.1 AA toegankelijk
