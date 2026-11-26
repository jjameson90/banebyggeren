# PST Banebyggeren

Et 3D-byggespill for kunstgressbaner. Finn en bane i kartet, se den med terreng, bygninger og vegetasjon rundt, og prøv rehabilitering eller nybygg med PST Sportsanlegg sine produkter.

**Åpne:** https://jjameson90.github.io/banebyggeren/

Hele appen er én fil (`index.html`) uten byggesteg, server eller installasjon.

## Bruk
- **Finn bane:** søk på banenavn, kommune, eier eller anleggsnummer, eller klikk en prikk i kartet.
- **Direktelenke:** `?bane=<anleggsnr>` åpner en bane rett i byggemodellen, f.eks. `https://jjameson90.github.io/banebyggeren/?bane=40149`.
- **Bygg:** bytt kunstgress, underlag og innfyll, tegn gjerder og ballfangernett, plasser mål, benker og lysmaster, legg til nye baner.
- **Før/etter:** slider og knapp sammenligner dagens anlegg med det planlagte.
- **Lagre og dele:** prosjekter lagres i nettleseren eller eksporteres som JSON. Terrenget og bygningene rundt banen lagres i prosjektet, så området ser likt ut når prosjektet åpnes igjen.

## Data og kilder
Når en bane åpnes, hentes bare dataene som dekker et område på 900 × 900 m rundt banen:

- **Kartgrunnlag på terrenget:** © Kartverket, topografisk norgeskart (WMTS-fliser, zoom 17–18, ca. 50–100 fliser). Kan byttes til gråtone, FKB detaljkart eller stilisert under Omgivelser.
- **Terreng:** Mapterhorn høydemodell (ca. 1 m), med Kartverkets høydedata som reserve.
- **3D-bygninger, baneflater, skog, vann og veier:** © OpenStreetMap-bidragsytere (ODbL), via OpenFreeMap/OpenMapTiles-vektorfliser (1–4 fliser). Overpass API brukes som reserve. Bygningshøyder er estimert.
- **Baner:** Anleggsregisteret, via PSTs baneoversikt. Appen har en innebygd kopi og henter den ferske lista fra baneoversikten ved åpning. Bare navn, sted, eier, dekkeår, størrelse og posisjon brukes.
- **Ortofoto** brukes ikke.

Terreng og kartgeometri lagres i prosjektet. Kartgrunnlaget fra Kartverket hentes på nytt når et prosjekt åpnes.

## Viktig
- **Produkter:** navnene er fra PSTs sortiment. Egenskaper og sertifiseringer er ikke gjengitt. Lysmaster er en illustrativ modul, ikke et bekreftet PST-produkt.
- **Priser:** alle priser i selgermodus er syntetiske testdata, ikke PSTs priser. Selgermodus er en demonstrasjonsbryter uten tilgangskontroll.
- **Innfyll:** polymerbasert granulat er merket med omsetningsforbudet fra 17. oktober 2031 (EU 2023/2055, tatt inn i norsk REACH-forskrift).
- Terrengestimater er ikke geotekniske vurderinger, og kalkylen er ikke et bindende tilbud.
