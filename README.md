# Kodtest - Avvikelsehantering

## Bakgrund
Vid en byggnadsbesiktning skapas avvikelser när fel påträffas. Varje avvikelse är kopplad till ett objekt (t.ex. brandsläckare eller dörr) som i sin tur är kopplad till ett rum, våningsplan, byggnad och fastighet. 

## Uppgift
Skapa en React-applikation som visar avvikelser från `data.json` i en lista.
Utforma listan så att den blir lätt för användaren att läsa, navigera i och använda.
Publicera källkod på github eller motsvarande.

## Funktionella krav
1. **Lista avvikelser** - Visa alla avvikelser från JSON-filen
2. **Viktig information** - Dessa tre fält ska prioriteras:
   - `name` (avvikelsens namn)
   - `buildingName` (byggnadens namn)
   - `roomName` (rummets namn)
3. **All data synlig** - Övriga fält ska vara primärt eller sekundärt tillgängliga för användaren (objekt, fastighet, prioritet, ansvarig, etc.).
   - Primärt - direkt synlig utan interaktion
   - Sekundärt - användaren kan behöva interagera med listan för att visa mer
   - ID-fält behöver ej visas
4. **Åtgärda avvikelser** - Användaren ska kunna markera en avvikelse som "Åtgärdad"
   - Status ändras från `rejected` till `resolved`
   - Visuell feedback när status ändras

## Tekniska krav
- React med TypeScript
- Använd den befintliga projektstrukturen
- Mobil- och desktopanpassad
- Komponentbibliotek får användas

## Begränsningar
- Listan behöver inte nödvändigtvis kunna filtreras eller sorteras

## Bedömningskriterier
- Kod-kvalitet och struktur
- TypeScript-användning
- UI/UX och tydlighet
- Komponentstruktur och återanvändbarhet
