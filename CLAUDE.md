# CLAUDE.md

Repo: Ouderenzorg

## Wat dit is

Next.js-app met een zorgwijzer voor ouderenzorg in Frankrijk: categorieën, definities (Frans en Nederlands), contacten en annuaires, met zoekfunctie met synoniemen. Het pakket heet ouderenzorg-frankrijk.

## Live adres

Niet in de repo vastgelegd (geen README, vercel.json of homepage in package.json).

## Opbouw

- src/app/page.tsx: de enige pagina (client component met weergaven dashboard, categorie, definities, contacten en annuaires)
- src/app/layout.tsx en src/app/globals.css
- src/data/zorgdata.json: alle inhoud (categories, definitions, contacten, annuaires)
- src/types/zorg.ts: TypeScript-types voor die data
- tailwind.config.js, tsconfig.json, package.json, LICENSE
- Geen api-routes en geen README

## Techniek

Next.js (app router), React, TypeScript, Tailwind CSS, lucide-react. Alle afhankelijkheden staan op latest. Scripts: dev, build, start, lint. Links naar bronpagina's lopen via Google Translate naar het Nederlands.

## Externe diensten en namen van omgevingsvariabelen

Geen databank en geen sleutels. Geen omgevingsvariabelen in de code.

## Hoe het live gaat

Niet in de repo vastgelegd (geen vercel.json of workflow).

## Regels en besluiten

Nog geen vastgelegd. Opmerking: alle pakketten staan op latest, geen besluit over vastzetten van versies vastgelegd.

Laatst nagelopen: 5 november 2026
