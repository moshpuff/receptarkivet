> **VIKTIG STATUSUPPDATERING 2026-12-05:** Detta dokument är historiskt och innehåller äldre statusuppgifter (116 recept, äldre byggläge och ikonval). Se den verifierade [chattöverlämningen från december 2026](CHATTOVERLAMNING_2026-12-05.md). Vid kontroll hade repot **257 recept**, **Tabler Icons stroke 2**, och den senaste GitHub Actions-körningen var röd på utrustningstestet. Verifiera aktuell `main` och `src/data/recipes.json` före arbete. Äldre beslut som inte motsägs av aktuell kod kan fortfarande användas.

# Receptarkivet – projektöverlämning och beslut

**Uppdaterad:** 5 december 2026  
**Syfte:** Bevara de viktigaste besluten från den långa Receptarkivet-chatten så att en ny projektchatt kan fortsätta utan att förutsätta att den gamla chatten är aktiv eller sökbar.

## 1. Vad Receptarkivet är

En **personlig svensk receptapp**, numera avsedd att byggas med **Angular och TypeScript**, som samlar de bästa möjliga hemmaversionerna av välkända rätter. Appen ska vara en *ren dröm* genom hela resan: **inspiration → planering → inköp → tillagning → resultat/återbesök**. Den ska upplevas **lättviktig, minimalistisk, snabb, välordnad och självklar att använda**, i synnerhet på mobil. Inte överbelasta användaren med text, filter, menyer eller beslut.

**Grundprincip:** Smak och konsistens kommer först; genomförbart hemma med vanliga svenska livsmedel och tydliga, fungerande instruktioner. Varje rätt har en välvald hemmagrundversion, och kan vid behov ha separata varianter. Recept kan förbättras om bättre källor eller metoder framkommer; inget generellt skrivskydd mot ändringar.

## 2. Research och redaktionell metod

- **Ingen låst källista.** Gör bred svensk och internationell research för varje ny maträtt: populära receptsajter, specialister, kockar, konditorier, restauranger, originalkällor och copycat-recept. Exempel: ICA, Arla, Köket.se, Recepten.se, Fredriks Fika, Camilla Hamid, Helan Shabani, Zeinas Kitchen, RecipeTin Eats, Serious Eats, J. Kenji López-Alt, Sally's Baking, King Arthur Baking, GialloZafferano, BBC Good Food, m.fl. **Helan Shabani är bara en jämförelsekälla, inte prioriterad framför andra.**
- Jämför dokumenterade betyg **och antal röster**, recensioners kvalitet, receptproportioner, teknik, originaltrogenhet, smak, textur, svensk tillgänglighet och praktisk svårighetsgrad. Ange inte gissade betyg eller röster som verifierade.
- Sök den godaste **realistiska hemmaversionen**, inte en kopia av en kockmetod som är opraktisk hemma. Anpassa till svenska förpackningar men inte på bekostnad av smak och textur.
- Recept ska ha tydliga svenska ingredienser och mängder, steg-för-steg, tid (helst **total tid skild från aktiv tid**), sats/portioner, smarta inköpsråd, tips och fallgropar, källor, kategori, ursprungsflagga och taggar. Näringsvärden kcal/protein/kolhydrater/fett per portion är **uppskattningar**; låtsas inte att varje anpassning är provlagad eller att all näring bygger på en officiell databas.
- En diabetesanpassad variant av varje recept har diskuterats som **framtida mål**. Verifiera faktiskt stöd i appen innan du säger att det finns.
- **En rätt i taget** vid löpande research om användaren inte uttryckligen väljer en hel grupp. Användaren har flera gånger valt grupper om 10–18 som därefter lagts in tillsammans.

## 3. Receptstatus: 116 recept

Det senast kontrollerade projektpaketet `Receptarkivet_GitHub_klart_for_repo.zip` innehåller `src/data/recipes.json` med **116 unika recept**. De **första 100** är bevarade från den fungerande fristående HTML-versionen `original-Receptarkivet-100.html`, som ingår i ZIP som säkerhetskopia. Recept 101–116 är senare tillägg. Det är alltså **116 i källprojektet**, inte enbart 100, 101 eller 106 som äldre chattdelar kan nämna.

**101–116 i rätt ordning:**

| Nr | Namn |
|---:|---|
| 101 | Kotletter i ugn med sambal och grädde |
| 102 | Kyckling Teriyaki med ris |
| 103 | Klassisk Västerbottensostpaj |
| 104 | Naan med vitlökssmör |
| 105 | Fattiga riddare med kanelsocker |
| 106 | Club Sandwich med kyckling och bacon |
| 107 | Kycklingsatay med jordnötssås |
| 108 | Scones – klassiska och frasiga |
| 109 | Key Lime Pie |
| 110 | Fläskfilégryta med champinjoner |
| 111 | Kycklingsouvlaki med tzatziki |
| 112 | Broccolisoppa med cheddar |
| 113 | Eggs Benedict med hollandaisesås |
| 114 | Lussekatter – saftiga saffransbullar |
| 115 | Pepparkakor – tunna och knapriga |
| 116 | Pavlova med grädde och bär |

**Nästa recept är #117.** Tidigare har HTML/Angular-uppdateringar gjorts i milstolpar om 10 recept; övergå gärna till kontinuerliga GitHub-commits och automatiska byggen när publiceringen fungerar, men ändra inte användarens innehåll utan anledning.

## 4. Designriktning och foton

- Estetik: mycket **ren, minimalistisk, luftig, tydlig, elegant**, med restaurang-/editorialkänsla men enkel praktisk information. Användaren vill undvika stora mängder text som stör gränssnittet.
- Tidigare beslutad färgpalett: **Charcoal `#202220`**, **Warm Ivory `#F4F2ED`**, **Stone `#D8D5CD`**, **Sage Grey `#A6AFA0`**. Det befintliga Angular-arvet har ännu delvis andra CSS-värden; förväxla inte framtida designmål med redan verifierat utseende.
- Önskat ikonbibliotek: **endast Tabler Icons, stroke 2**; små ingrediens-/verktygsikoner är önskvärda om de underlättar, inte som dekoration. Verifiera i koden om det faktiskt är infört; nuvarande app kan använda emoji/tecken.
- Matfoton: realistiska, aptitliga, snygg restauranguppläggning, ofta nordisk/editorial och ibland mörkare känsla, men **inte samma tallrik, vinkel eller komposition i alla bilder**. Inte alltför inzoomat. Bilder och appens visuella språk ska matcha. Bilder av rätt maträtt saknas till stor del i Angular-prototypen; bildfrågor/bildrättigheter är inte avslutade.
- All UI ska kännas **lättviktig**. Undvik gimmicks, tung animation, AI-beroenden och ett för stort antal globala menyer.

## 5. IA, UX och prioriterade användarresor

**Övergripande användarresa:** Hitta → Planera & handla → Laga → Resultat.

- **Hitta:** sökning, kategorier, taggar, ursprungsfilter, favoriter och receptdetalj.
- **Planera & handla:** lägg till flera recept, välj ½/1/2 sats per rätt, inköpslista med avbockning/kopiering/utskrift. Inköpsavbockning och ingrediensavbockning i köket måste vara åtskilda. Inköpslistan är för närvarande *per recept* (inte säker normaliserad summalista för likadana ingredienser från flera recept).
- **Laga:** eget köksläge med ett steg åt gången, lättåtkomliga ingredienser, sparat framsteg, tydliga föregående/nästa; lätt att använda med en hand och smutsiga händer.
- **Resultat:** markera som lagat, spara datum och egna anteckningar lokalt. Ingen autentisering krävs.
- **Middagshjälpen:** Startsidan har ett diskret flöde ”Vad ska vi äta ikväll?” för hungriga, tidspressade användare. Max **två val** (15/30/45 min/mer samt ork: få moment/normal), visa **högst tre** rimliga förslag, ge tre andra förslag, öppna direkt recept/köksläge. Överskrid inte den angivna totala tiden; **låg aktiv arbetsinsats är inte samma sak som kort total tid**. Den första versionen använder lokal, redaktionellt granskad urvalslogik i `src/app/core/dinner-recommender.ts` utan AI eller backend.
- Inga onödiga krav på registrering av skafferi eller veckoplanering. Spara användarens uppmärksamhet för matlagningen.
- Fokus på mobil, läsbarhet, korrekt informationshierarki, tillgängliga touchytor, tydligt fokus, meningsfulla tomma lägen, tangentbord/skärmläsare och WCAG 2.2 AA som riktlinje. Faktiskt tillgänglighetsgodkännande har **inte** gjorts.

## 6. Teknik och källfiler

- Angular **21**, TypeScript, fristående komponenter, JSON-receptdata utan nödvändig backend eller databas.
- Viktiga filer: `src/data/recipes.json`, `src/app/pages/home.component.*`, `detail.component.*`, `shopping.component.*`, `cook.component.*`, `src/app/core/recipe-store.service.ts`, `dinner-recommender.ts`, `src/styles.css`.
- Hash-baserad router för statisk publicering, `localStorage` för favoriter, inköpslista, portionsval, köksprogress och anteckningar. `localStorage` **följer inte automatiskt med mellan domäner eller file:// och HTTPS**.
- PWA-manifest och service worker är förberedda men inte liveverifierade.
- Ingen Cloudflare-implementation ska göras nu – användaren vill **vänta med Cloudflare**.

## 7. Verifiering och öppna fel

**Tidigare godkända kontroller enligt projektets dokumentation:**
- 116 unika recept, dataschema, koppling till de 100 ursprungliga recepten.
- `npm run test:data`, `npm run test:logic` och `npm run test:static` i miljö där logiktester kunde köras.
- Sök-/filterlogik, ½/1/2 skalning, sparade favoriter/inköpslista/anteckningar, säker hantering av skadat localStorage, middagshjälpens tidsgränser.

**Inte godkänt/inte kört:** Fullständig `npm install`, verklig `ng build`, Playwright E2E i riktig Angular-runtime, riktig mobil- och datorvisning, PWA-installation/offline, verkliga användartester och full WCAG 2.2 AA-granskning. Tidigare arbetsmiljö rapporterade DNS-felet `EAI_AGAIN` mot npm-registret. **Påstå inte att appen är fullständigt testad eller publicerad innan detta verifierats.**

**Kända datakontroller som återstår:** I de ursprungliga 100 recepten har Ryttarkaka, Kladdkaka och Brownies skillnader mellan näringsvärdets portionsantal och receptets standardantal. Är bevarat i originalskick men måste granskas innan näringsvärden per bit beskrivs som exakta.

## 8. GitHub – verklig status vid överlämningen

- Användaren har skapat det **publika** repot: https://github.com/moshpuff/receptarkivet
- GitHub-anslutningen är verifierad och har administrativ skrivbehörighet.
- **Uppladdningen av hela projektet har påbörjats men ska inte antas vara slutförd.** Den enda fil som säkert hade skapats på GitHub vid kontrollen var `.gitignore` (initial commit `071a7a11599cd85e381b1ad5d46f741049be3fa0`). Projektets ZIP och källor finns i den aktuella konversationens bilagor; kontrollera nya commits innan du fortsätter.
- Senaste kompletta projektpaketet: `Receptarkivet_GitHub_klart_for_repo.zip` (53 ZIP-poster, varav vissa kompilerade testutdata inte ska versionshanteras). Paketet innehåller Angular-kod, **116 recept**, den gamla HTML-backupen, tester och `.github/workflows/pages.yml`.
- Workflowen för GitHub Pages är **förberedd**, men ingen live-URL eller lyckad Actions-körning får påstås förrän GitHub rapporterar det. Planerad preview-URL vid lyckad Pages-publicering: `https://moshpuff.github.io/receptarkivet/`.
- Användaren vill kunna **titta på appen via GitHub/GitHub Pages** och har ännu uttryckligen **inte** bett om Cloudflare-publicering.

## 9. Omedelbar checklista för nästa chatt

1. Utgå från detta dokument + det verkliga Angular-paketet, **inte äldre stale statusmeddelanden**.
2. Kontrollera GitHub-repots aktuella innehåll och commit innan ny uppladdning. Fortsätt ladda upp projektfilerna om något saknas, utan att förstöra existerande filer.
3. Se till att `src/data/recipes.json` innehåller exakt 116 recept och att HTML-backupen bibehålls.
4. Få GitHub Actions att köra `npm install`, datatester, logiktester och en riktig Angular-produktionsbyggning; åtgärda uppkomna fel.
5. Aktivera GitHub Pages i **Settings → Pages → GitHub Actions** när koden finns där, kontrollera riktig URL och mobile/desktop. Ge användaren en **verifierad** förhandsvisningslänk först när publiceringen verkligen är klar.
6. Därefter fortsätt IA/UX/UI- och tillgänglighetsgranskning med riktiga scenarier och användartester, utan att göra appen tyngre.
7. Nästa recept blir #117. Följ bred och källkritisk receptresearch och svenska inköpsmått.

## 10. Projekt- och chattarkivering

Att **arkivera chatten** raderar normalt inte själva konversationen från kontot, men minne och framtida referenser bör inte behandlas som en garanterad, fullständig projektspecifikation. Spara därför denna överlämning som **projektkälla** i ChatGPT (öppna meddelandemenyn på sammanfattningen och välj *Lägg till i projektkällor*; alternativt ladda upp filen till projektets källor) och behåll dokumentet i GitHub-repot. Själva arkiveringsåtgärden måste användaren utföra från chattens meny om den inte kan göras med verktyg.