# Gin Rummy — Poängräknare ♠ ♥ ♣ ♦

En enkel, mobilanpassad webbapp för att hålla räkningen på poäng i Gin Rummy. Körs helt lokalt i webbläsaren — ingen server, inget konto, ingen installation.

## Funktioner

- **2–4 spelare** med egna namn
- **Lägg till poäng** efter varje omgång, med snabba +/- 5-knappar
- **Löpande totalpoäng** för varje spelare, med ledaren markerad
- **Målpoäng (valfritt)** — flaggar automatiskt vem som vunnit när någon når målet
- **Poänghistorik** per omgång, med möjlighet att klicka på en tidigare siffra för att rätta den
- **Ångra senaste omgången** om du matar in fel
- **Sparas automatiskt** i webbläsaren — stäng fliken och kom tillbaka utan att förlora poängen
- **Ljust/mörkt tema** — växla mellan grönt filtbord med krämfärgade kort eller tvärtom
- Byggd för att fungera lika bra på mobil som på dator

## Använda appen

### Direkt i webbläsaren
Öppna `gin-rummy-poang.html` genom att dubbelklicka på filen, eller dra in den i valfri webbläsare.

### Via GitHub Pages
Om Pages är aktiverat för det här repot hittar du appen live på:
```
https://<ditt-användarnamn>.github.io/<repo-namn>/gin-rummy-poang.html
```

## Teknik

Ren HTML, CSS och JavaScript i en enda fil — inga beroenden, inga byggsteg. Poäng och tema sparas lokalt via `localStorage` i din egen webbläsare; ingen data skickas eller lagras någon annanstans.

## Licens

Fri att använda och ändra efter eget tycke.
