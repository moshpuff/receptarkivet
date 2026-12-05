# Receptarkivet – beslut, tillgångar och överlämning från lång projektchatt

**Sammanställd och kontrollerad: 5 december 2026.**  
**Syfte:** Bevara de avgörande besluten i denna chatt inför arkivering och ge en ny projektchatt en tillförlitlig startpunkt.  
**Projekt:** Recept (ChatGPT) / `moshpuff/receptarkivet` (GitHub).  
**Viktig princip:** Kontrollera alltid det *aktuella* repot innan du drar slutsatser av gamla statusmeddelanden eller denna historiska chatt.

## 1. Källornas prioritet och aktuellt läge

**Källan till receptens aktuella innehåll är** [`src/data/recipes.json`](https://github.com/moshpuff/receptarkivet/blob/main/src/data/recipes.json), och för den implementerade webbappen är det GitHubs `main`-gren som gäller.

Verifierat via GitHub 2026-12-05:

- **257 recept med 257 unika ID:n**, inte 116. Den långa chatten följer utvecklingen från den ursprungliga HTML-boken med 100 recept till Angular med 116; **många senare recept lades till i andra projektchattar och på GitHub**.
- Publikt repo: https://github.com/moshpuff/receptarkivet. Preview-adress: https://moshpuff.github.io/receptarkivet/ (en tidigare fungerande publicering finns; påstå inte att *senaste* commit är live innan CI är grön).
- Recept-ID ska vara stabila så att favoriter, anteckningar, bildfiler och inköpslistor inte tappar sina kopplingar.
- Den gamla HTML-versionen `original-Receptarkivet-100.html` är en **historisk säkerhetskopia**, inte ett facit som förbjuder förbättringar av de första 100 recepten.
- **UI använder numera Tabler Icons, outline, stroke 2**, enligt [`docs/ICON_SYSTEM.md`](https://github.com/moshpuff/receptarkivet/blob/main/docs/ICON_SYSTEM.md). Chatten beskriver ett äldre skede med Lucide-ikoner; **det är överspelat**. Rubriktypsnitt: **Fraunces Variable**. Brödtext: **DM Sans Variable**. Självhostade resurser prioriteras.
- Nuvarande design- och färgbeslut: **Charcoal `#202220`, Warm Ivory `#F4F2ED`, Stone `#D8D5CD`, Sage Grey `#A6AFA0`**, enligt [`docs/DESIGNSYSTEM.md`](https://github.com/moshpuff/receptarkivet/blob/main/docs/DESIGNSYSTEM.md).
- Landsflaggor ska vara **lokala SVG**, inte emoji-tecken som visas som `SE`, `US` på Windows. Projektet har redan löst detta; återinför inte emoji som enda flaggkälla.
- I repot finns **fem par WebP-bilder** (kort + detalj) för `carbonara`, `fish-and-chips`, `creme-brulee`, `philly-cheesesteak`, `tiramisu`. Dessa är dokumenterade som **förhandsbilder beskurna och uppskalade ur ett kollage**, inte slutliga individuellt högupplösta bilder. Se [`docs/BILDPILOT_5.md`](https://github.com/moshpuff/receptarkivet/blob/main/docs/BILDPILOT_5.md). Anta inte att tidigare bildpaket med fyra andra recept har laddats upp; vid kontrollen saknades deras filer i repot.
- **Senaste GitHub Actions-körning 5 december 2026 misslyckades** i `test:logic`: testet för ordning/urval av utrustning förväntade `Bakplåt` men fick `Termometer` som sjätte verktyg. Det är en test-/utrustningslogikfråga; inget bevis för att alla andra funktioner är trasiga eller att senaste versionen är publicerad. Se https://github.com/moshpuff/receptarkivet/actions/runs/47566685123. Senaste observerade lyckade körning i den kontrollerade listan var 24 november 2026. Åtgärda och verifiera detta innan nya versionslöften.

**OBS:** Det befintliga dokumentet `docs/PROJEKTOVERLAMNING.md` innehåller viktiga äldre beslut men **inaktuella statusuppgifter** (116 recept, äldre bygg-/repo-läge och ikonval). Detta dokument är en daterad komplettering och har företräde vid dessa motsägelser. Kontrollera alltid faktisk live-kod och senaste Action-resultat igen.

## 2. Receptarkivets mål – viktigast att bevara

Bygg en **egen, mycket genomarbetad svensk receptapp**, som samlar de **godaste och mest pålitliga hemmaversionerna** av populära rätter från hela världen. Varje rätt har en stark grundversion, som kan kompletteras med valfria, tydligt avgränsade varianter. Inget recept är låst mot förbättringar.

**Smak och konsistens först**, men receptet ska samtidigt gå att laga hemma med vanliga svenska ingredienser och förpackningar. Recepten ska vara enkla att förstå, tydligt stegindelade, rimligt tidsatta och hjälpa användaren att lyckas. Undvik enbart exklusiva restaurangtekniker som inte tillför verklig nytta i hemmaköket.

**Researchmetod:** Gör bred svensk och internationell källjämförelse per rätt. Lär av kokböcker, originaltraditioner, kockar, restauranger, bagerier, konditorier, matvetenskap, trovärdiga recensioner och uppskattade receptutvecklare. Jämför faktisk smaklogik, proportioner, teknik, originaltrogenhet, betyg *med antal röster* och svenskt inköpsutbud; hitta inte på recensioner eller provlagningar. Copycat-rätter ska ligga så nära originalet som realistiskt är möjligt. Dokumentera källor och vad som faktiskt är verifierat.

**Receptdata:** Svenska mängder, ingrediensgrupper, portioner/skalning, riktig total tid inklusive kylning/jäsning/marinering, gärna separat aktiv tid, välordnade steg, svårighetsgrad, råvarutips, smarta inköp, hållbara serveringsförslag, källor, kategori, ursprungsland, relevanta taggar samt **uppskattade** näringsvärden. Diabetesanpassade kompletta versioner har diskuterats men **ska inte antas vara implementerade**. Kontrollera appstödet först.

**Varje recept kan redigeras om det förbättrar utfallet**; behåll ID och dokumentera skillnaden. Följ [`docs/expert/REDAKTIONELL_STANDARD.md`](https://github.com/moshpuff/receptarkivet/blob/main/docs/expert/REDAKTIONELL_STANDARD.md) och de redaktionella registren. Påstå inte att recepten är provlagade eller näringsberäknade med officiell precision om det inte stämmer.

## 3. App och användarupplevelse

**Användarresa:** Hitta recept → Planera & handla → Laga steg för steg → Resultat och egna anteckningar.

- Startsida: ren, luftig, inspirerande; effektiv sökning, kategorier/taggar/land, favoritfilter och vackra receptkort. **Inte för mycket text**.
- Middagshjälpen "Vad ska vi äta ikväll?": helst två enkla val (total tillgänglig tid och ork), därefter högst några relevanta förslag. **Låg arbetsinsats är inte kort total tid**. Inga påhittade träffar.
- Receptdetalj: lockande, korrekt foto, namn, kort intro, portioner/tid, ingredienser, tydliga matlagningssteg, tips, källor och diskreta tillval.
- Inköpslista: flera recept, skalning ½/1/2 sats, avbockning, utskrift/kopiering. Inköpsbockning och avbockning av förberedda råvaror i köksläget ska vara separata. Små Tabler-ikoner kan visa ingrediens-/verktygstyper utan att ersätta text.
- Köksläge: ett steg åt gången, lättanvänd navigation med tydlig framstegsvisning, personliga noteringar och lagat-datum; mobilvänligt och tillgängligt.
- Ingen onödig inloggning, backend, dyr AI-koppling eller tung animation. Favoriter och anteckningar sparas för närvarande lokalt i webbläsaren och synkroniseras inte automatiskt mellan enheter/domäner.
- GitHub/GitHub Pages är nuvarande demonstrationsmiljö. **Avvakta Cloudflare** tills användaren uttryckligen väljer det.

## 4. Receptbilder – bestämd konstnärlig och redaktionell standard

Användaren vill nu prioritera **AI-genererade, verklighetstrogna receptillustrationer med professionell restaurang-/kokbokskänsla**. Stilreferens: [restaurang Pulls matgalleri](https://resto.pull.ee/#galerii). Inspirationskänslan ska inte innebära kopiering av deras fotografier.

**Fotografisk känsla:** Nordisk, premium, varm, elegant, naturlig, gärna lite mörkare neutrala omgivningar och mycket vacker mat. Riktat mjukt ljus med realistiska skuggor, aptitliga råvaror, trovärdiga ytor och riktig restauranguppläggning som går att återskapa hemma. Bakgrunder ska vara lugna; själva maten får gärna lysa. Undvik stockfoto, uppenbar AI-glans, översaturering, orealistiska portioner, slumpmässiga örtkvistar och överstylad fine dining.

**Variation är uttryckligt krav.** **Använd inte samma vinkel, tallrik, komposition, rekvisita eller bakgrund för alla rätter.** Välj från ovanifrån till låg sidovinkel utifrån vad som bäst visar respektive rätt (paj/sallad ovanifrån, burgare/tiramisu från sidan etc.). Bildspråkets sammanhang ska komma från kvalitet, ljus och redaktionell stringens – inte repetition. Dra inte kameran för nära som standard; låt gärna hela tallriken synas med luft för beskärning.

**Recepttrohet är absolut viktigast.** Bilder måste avbilda rätt råvaror, tillagning, texturer, såser, färg, proportioner, tillbehör och enbart godkänt garnityr. Om bilden kräver en extra ingrediens måste receptet uttryckligen kompletteras efter separat bedömning, aldrig smygändras. Exempel från piloten: Club Sandwich-grundreceptet har **inte pommes**; Caesarsalladen måste ha kyckling och får inte slumpmässiga tillbehör; Key Lime Pie ska ha digestiveskal, limefyllning och grädde – inte maräng; Wallenbergare ska ha kalvfärsbiff, puré, ärtor, lingon och brynt smör; Pavlova ska ha tillåtna bär och grädde, inte myntablad bara för dekoration.

**Tekniskt:** En visuellt ren bild per recept, i optimerad **WebP**, normalt 4:3 för receptkort och beskärbar till 3:2 för detalj. Två utstorlekar per godkänd bild (`<id>-card.webp` och `<id>-hero.webp`), optimerad för prestanda, lazy loading i kort och lokala filer/offline när möjligt. Text, landflaggor och andra UI-etiketter ska inte bakas in i bilden; använd appens egna kontroller. AI-bilder ska tydligt och diskret märkas **AI-illustration**, inte påstås vara dokumentation av en provlagad rätt. Utan godkänd bild ska appen visa befintlig reservillustration.

**Beslutsstandard i repot:** [`docs/expert/BILDSTANDARD.md`](https://github.com/moshpuff/receptarkivet/blob/main/docs/expert/BILDSTANDARD.md), [`docs/RECEPTBILDER_STILGUIDE_OCH_PILOT_10.md`](https://github.com/moshpuff/receptarkivet/blob/main/docs/RECEPTBILDER_STILGUIDE_OCH_PILOT_10.md), [`docs/RECEPTBILDER_PILOT_KVALITET.md`](https://github.com/moshpuff/receptarkivet/blob/main/docs/RECEPTBILDER_PILOT_KVALITET.md).

### Bildpilot från denna chatt – tio prioriterade motiv

| Recept | Rekommenderad vy | Recepttrohet att kontrollera |
|---|---|---|
| Kycklingsatay med jordnötssås | 35° snett framifrån | Spett, jordnötssås, ris, gurka; undvik extra koriander |
| Fläskfilégryta med champinjoner | 50° snett ovanifrån | Svamp, gräddsås, ris; endast ev. persilja |
| Key Lime Pie | 15° låg sidovy | Digestivebotten, limefyllning, vispad grädde |
| Caesarsallad med kyckling | 90° uppifrån | Romansallad, kyckling, parmesan, krutonger, dressing; inte bacon |
| Lasagne | 20° låg sidovy | Ragù, béchamel, lasagneplattor, rätt osttäcke |
| Wallenbergare | 45° från bordet | Ljust gyllene kalvfärsbiff, puré, ärtor, lingon, brynt smör |
| Tiramisu | 10° nära ögonhöjd | Kaffeindränkta savoiardi, mascarpone och kakaopulver |
| Broccolisoppa med cheddar | 75° nära ovanifrån | Grön broccoliostsoppa med krutonger |
| Club Sandwich med kyckling och bacon | 10° låg sidovy | Tre brödskivor, kyckling, bacon, romansallad, tomat; inga pommes |
| Pavlova med grädde och bär | 55° snett ovanifrån | Maräng, grädde, jordgubbar, hallon, blåbär, ev. passionsfrukt; ingen mynta |

**Historik:** Denna chatt framställde tio AI-originalbilder, olika kollage och WebP-pilotpaket. Fyra separata motiv (fläskfilégryta, Key Lime Pie, tiramisu, broccolisoppa) bedömdes **preliminärt godkända** i den tidigare omgången. De sex övriga krävde justeringar. Dessa beslut innebar **inte** att bildfilerna automatiskt hamnade i GitHub; aktuell repo-lista visar fem *andra* motiv, varav tiramisu överlappar. Originalen från chatten har sammanställts som ett separat arkiv för användaren – de ska inte förväxlas med godkända slutbilder. Kollage med namn/flaggbadges inbakade i bilden ska inte användas som produktionskort.

## 5. Teknisk metod och kvalitetsgrindar

- Angular 21, TypeScript och JSON-data; statisk distribution via GitHub Pages/Actions, routing anpassad för statisk publicering, PWA/service worker när verifierad.
- Lägg kodändringar i **rätt repo och gren**. Gör inte anspråk på att förändringen syns förrän byggning och publicering verkligen rapporterar `success`. Testa också i riktig webbläsare när verktyg finns.
- Tester: receptschema, redaktionellt register, ingredienser, verktygsinferens, portionsskalning, källor, sökning, sparade favoriter/anteckningar, inköp, köksläge, bild-fallback, PWA/offline och tillgänglighet. Godkänt statiskt test ersätter inte visuell/webbläsarverifiering.
- För närvarande är **CI röd** (2026-12-05): `tests/verify-logic.cjs` rad omkring 50, utrustningsförväntning `Bakplåt` vs faktiskt `Termometer` på sjätte plats. Kontrollera om regressionen ligger i testförväntan eller i `recipe-presentation.ts`; reparera endast med faktastöd och kör om tester. Publik Pages-URL får inte tolkas som bevis för att senaste main är live.
- Se även [`docs/INGREDIENSER_OCH_UTRUSTNING.md`](https://github.com/moshpuff/receptarkivet/blob/main/docs/INGREDIENSER_OCH_UTRUSTNING.md) och `docs/expert/` för aktuell produktions- och forskningsstandard.

## 6. Öppna punkter – rekommenderad arbetsordning

1. **Rätta och verifiera den senaste CI-konflikten** utan att ändra innehåll eller arbetsflöden i onödan.
2. **Samordna äldre handover med verklig status:** 257 recept, Tabler Icons och senare design-/bildbeslut går före äldre chattuppgifter om 116 och Lucide. Ändra inte recepten enbart för att få dem att matcha en gammal version.
3. **Bildpilot:** Regenerera eller granska individuella högupplösta motiv för alla tio, korrigera tillbehör, vinklar, realism och beskärning. Först därefter uppdatera WebP-filer och appens godkännandelista. Bevara befintliga fem pilotbilder tills bättre ersättningar är verifierade.
4. **Mobil-/desktopgranskning** av kort, detalj, inköpslista, köksläge, filter, typografi och faktisk bildladdning.
5. Fortsätt **bred och källkritisk receptförbättring** över hela arkivet med prioritering i granskningsregister, och lägg till nya rätter endast efter kontroll mot alla 257 ID:n. Ingen påhittad automatisering. Verifiera faktiskt existerande schemaläggningar innan ändring.
6. Förbättra på sikt diabetesvarianter, uppskattade näringsvärden, ingrediens-/utrustningsikoner och serveringstips med separata kvalitetsgrindar; undvik att göra appen tyngre.

## 7. Viktiga filer och reservkopior

**I GitHub-repot** ligger de bestående recepten, kod, designsystem, expertdokument, bildprompter och de publicerade pilotbilderna. Följ de specifika filerna ovan.

**Från denna chatt finns lokalt/genererat bildmaterial** som historiskt **inte ska antas vara fullständigt uppladdat till GitHub**: tio separata PNG-original, en kontaktkarta, tre inspirationskollage samt två ZIP-förpackningar med WebP-pilotmaterial. Ett separat arkiv, `RECEPTARKIVET_BILDER_FRAN_CHATT_2026-12-05.zip`, sammanställer dessa så att användaren kan spara eller lägga till det som projektfil. Behåll kopior utanför chatten om de ska vara garanterat tillgängliga i andra arbetsflöden.

## 8. Arkivering av den här projektchatten

- **Arkivera, radera inte** – arkivering döljer chatten i sidofältet men låter den vara sökbar och återöppningsbar enligt ChatGPT:s regler. Det skapar inte en automatisk projektfil av alla meddelanden.
- Lägg gärna denna sammanfattning som **projektkälla** i ChatGPT via en filuppladdning till projektet Recept eller genom att spara ett relevanta assistentsvar med **Lägg till i projektkällor**.
- ChatGPT:s arkiveringsknapp behöver användas av användaren i appens chatmeny; den är inte tillgänglig som skrivåtgärd i denna assistents verktyg. På Android: öppna chattlistan, långtryck på chatten, välj **Arkivera** och bekräfta.
- **Varning:** Om chatten är knuten till en schemalagd uppgift kan arkivering påverka den. Kontrollera automatiken innan du arkiverar en chatt som fungerar som schemaläggningens resultat-/aktivitetsyta.

---

**Fortsättningsinstruktion till ny projektchatt:** Läs denna fil och de aktuella repofilerna först. Utgå från **257 recept** och dagens implementation, inte ett äldre 116-receptsbyggsteg. Behåll kärnlöftet (extremt god och enkel hemmamat), Tabler Icons stroke 2, Fraunces/DM Sans, minimalistisk design och recepttroget AI-matfoto med varierande kameravinklar. Kontrollera GitHub Actions före publik status. Ge ett kort förändringsprotokoll efter varje faktisk uppdatering.