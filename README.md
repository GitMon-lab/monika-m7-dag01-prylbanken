# Prylbanken · Dag 1 (start)

Du bygger **Prylbanken**, en sajt där grannar lånar prylar av varandra. Under modulen växer samma case dag för dag. Varje dag får du ett nytt repo som börjar där gårdagens facit slutade.

Dag 1: React-komponenter, JSX och TypeScript.

## Kom igång

```bash
npm install
npm run dev        # startar sidan på http://localhost:5173
```

I en andra terminal:

```bash
npm test           # kör alla tester en gång
npm run test:watch # kör om testerna varje gång du sparar (tips: låt den stå och rulla)
npm run typecheck  # låter TypeScript leta fel i hela projektet
```

## Så här jobbar du

1. Börja i `src/utils/format.ts` (steg 1). Läs kommentaren, gör uppgiften, kör `npm test`.
2. Fortsätt i ordning: `Header.tsx` (2) → `Footer.tsx` (3) → `PrylKort.tsx` (4) → `Prylar.tsx` (5) → `App.tsx` (6).

3. Varje fil har en UPPGIFT-kommentar överst. Ta bort `<div>… kommer här</div>` och bygg det som beskrivs.
4. Målet: **alla tester gröna** och sidan ser ut som Prylbanken i webbläsaren.
5. Bonus: `src/bonus/Trasig.tsx` har fem små fel. Hitta och rätta dem.

Från start: 23 av 25 tester är röda. Två bonustester är redan gröna,
för React tolererar `class` i webbläsaren. Men `npm run typecheck` visar att det ändå är fel.

## Regler

- Komponentnamn börjar med stor bokstav.
- `className`, inte `class`. `htmlFor`, inte `for`.
- Bara ett rotelement per komponent. Använd `<>…</>` om det behövs.
- Skriv inte i `*.test.tsx`. Testerna är facit för vad som ska bli rätt.

## Inlämning

Lägg koden på GitHub (din fork) och svara på dagens Forms med länk och reflektion. Skicka bara in när `npm test` är grön eller när du har kommit så långt du hinner.
