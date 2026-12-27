[README.txt](https://github.com/user-attachments/files/36886121/README.txt)
# SIF – Hitta en domare

Detta är en fristående, statisk webbkarta byggd från `Domarlista hemsidan 2026-10.xlsx`, fliken **Aktiva**.

## Publicera gratis med GitHub Pages
1. Skapa/logga in på ett GitHub-konto.
2. Skapa ett nytt repository, t.ex. `sif-domarkarta`.
3. Ladda upp `index.html` från den här mappen till repositoryts rot.
4. Öppna **Settings → Pages**.
5. Under **Build and deployment**, välj **Deploy from a branch**, välj `main` och `/ (root)`, och spara.
6. Efter publicering får du en webbadress av typen `https://DITT-GITHUB-NAMN.github.io/sif-domarkarta/`.
7. Lägg den länken på SIF:s webbplats.

## Funktioner
- Filter för Sportdomare, GK-domare och Gæðingalistdomare.
- Sökning på domarnamn, ort och nivå.
- Domare på samma ort grupperas i en markering.
- Popup visar namn, kategori och nivå.
- Inga telefonnummer eller e-postadresser publiceras.

## Viktigt om kartans data
- Källan är SIF:s uppladdade Excel-fil, fliken `Aktiva`, version oktober 2026.
- Kartan visar orter, inte exakta adresser.
- Poster utan ort kan inte placeras på kartan. En utländsk ort visas i informationsnotisen men inte på Sverigekartan.
- Kartpositioner hämtas från Photon/OpenStreetMap när besökaren öppnar sidan. Det kräver internetanslutning. För en permanent produktionslösning bör orternas koordinater verifieras och sparas direkt i datafilen.
- Kartan använder OpenStreetMap som kartunderlag. Följ deras användningsvillkor och attribution.
