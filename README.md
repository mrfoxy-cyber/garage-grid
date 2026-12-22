# Övning 2 – Parkeringshus med CSS Grid

Fem fordon delar på sex parkeringsrutor. Limousinen tar upp två rutor på höjden och körbanan i mitten hålls fri. Övningen visar hur CSS Grid kan styra både placering och storlek i ett rutnät på 3 × 3.

![Parkeringshuset centrerat på en mörkblå sida med en körbana mellan två kolumner av parkeringsrutor](garage-overview.png)

## Öppna sidan

Öppna [övning2.html](övning2.html) direkt i en webbläsare. Se till att [garage-grid.css](garage-grid.css) ligger i samma mapp. Ingen installation eller webbserver behövs.

## Så fungerar rutnätet

`.grid-garage` har tre rader som är 100 px höga. Kolumnerna har bredderna `1fr 1.5fr 1fr`, så körbanan får 50 % mer bredd än var och en av sidokolumnerna.

```css
.roadway {
    grid-column: 2;
    grid-row: 1 / span 3;
}

.vip-limo {
    grid-column: 3;
    grid-row: 2 / span 2;
}
```

Talet före snedstrecket anger var placeringen börjar. `span` anger hur många rader elementet tar upp. Körbanan börjar på rad 1 och sträcker sig över alla tre raderna. Limousinen börjar på rad 2 och fyller de två nedersta rutorna till höger.

Den röda bilen har en fast plats längst upp till vänster. CSS Grid placerar automatiskt taxin, den blå bilen och bussen i de lediga rutorna i den ordning de står i HTML-filen.

<details>
<summary>Visa en närbild av parkeringsrutorna</summary>

![Parkeringshuset med tre fordon till vänster, en körbana i mitten och en taxi ovanför limousinen till höger](garage-grid.png)

</details>

## Prova själv

Ändra en variabel i `:root` i CSS-filen, spara och ladda om sidan.

- Ändra `--spacing` från `10px` till `16px` för att öka både avståndet mellan rutorna och utrymmet innanför garagets kant.
- Ändra `--accent-color` från `#ff6a00` till `#40c9ff`. Parkeringsrutornas kanter får den nya färgen direkt. Rubriken får en mörkare nyans genom att `color-mix()` blandar accentfärgen med sidans bakgrundsfärg.
