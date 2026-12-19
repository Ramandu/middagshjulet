# Forslag til nye retter i hovedbiblioteket

Retter som foreslås til de innebygde rettene i appen (`D` i `web/index.html`), som alle husstander har. Lista er kuratert av eieren av repoet. Andre husstander legger inn egne retter i appen.

## Slik gjør vi det

1. **Forslag:** send lenken til oppskriften, så føres den opp under «Forslag» med dato. Kan ikke siden leses fra skymiljøet, sender du et skjermbilde eller limer inn ingredienslisten.
2. **Inn i appen:** retten bygges inn i grenen `neste` og slippes med neste versjon (se `CLAUDE.md`).
   - Navnet er norsk og beskrivende, slik som de andre rettene.
   - Mengdene regnes om til 5 porsjoner. Rettene er lagret for 5, og appen skalerer til husstanden. Står det ikke antall porsjoner i oppskriften, skrives det i merknaden hvordan det er regnet.
   - Varer som må kjøpes, legges under `i` med avdeling. Ferskvarer som ikke holder hele uka, merkes som ferske. Det man vanligvis har hjemme (krydder, olje, ris, sauser på flaske osv.), legges under `k`.
   - Hvis det passer, får retten kjøkken (`c`, f.eks. «Thai»), tagger (`veg`, `fisk`, `helg`, `tex`, `ny`), tid (`t`) og lenke (`url`).
   - Har oppskriften en nettside, tas bare navn, mengder og varer med. Lenken viser til fremgangsmåten.
   - Kommer oppskriften fra en bok, står boka, sidetallet og oppskriftens tittel i merknaden. Fremgangsmåten (`m`, ett steg per element) skrives om med egne ord, ikke av fra boka, og uten å korte den mye ned. Den vises i appen med knappen «Oppskrift».
   - ID-en (nøkkelen i `D`) må være ny. Sjekk at den ikke finnes fra før, f.eks. finnes `tagine` allerede. En ID som er brukt to ganger, overskriver den andre retten uten feilmelding.
3. **Sluppet:** retten flyttes ned til «I appen» med versjonsdato.

Flere retter samles før de sendes inn til `neste` i én pull request.

## Forslag fra brukere

Brukere sender forslag fra appen (Rettene → «Foreslå en rett til alle»). De ligger i Netlify under Forms → «forslag», og føres inn her når eieren har sett på dem.

## Forslag

| Dato | Rett | Lenke | Merknad |
|---|---|---|---|
| 2026-11-24 | Boeuf Bourguignon | https://farminsittkjokken.com/boeuf-bourguignon-og-babelsk-forvirring/ | Fra skjemaet i appen («Familien test»): «Denne er veldig god!». Nettstedet er ikke tillatt i skymiljøet ennå, så ingredienslisten er ikke lest. |

## Bygget inn, kommer med neste versjon

Ingen nå.

## I appen

| Sluppet | Rett i appen | Kilde | Merknad |
|---|---|---|---|
| 2026-12-19 | Ribbe med medisterkaker, surkål og rødkål, `ribbe` | https://www.matprat.no/oppskrifter/tradisjon/ribbe/ | Julemat (tagg `jul`). Surkål, rødkål, medisterkaker og saus til ribbe fra Matprats egne oppskrifter. Alt regnet om til 5. Poteter er lagt til. |
| 2026-12-19 | Pinnekjøtt med kålrotstappe, `pinnekjott` | https://www.matprat.no/oppskrifter/tradisjon/pinnekjott-med-rotmos/ | Julemat. Oppskriften er for 5. Saus til pinnekjøtt fra Matprat, regnet om fra 4. |
| 2026-12-19 | Lutefisk med bacon, ertestuing og poteter, `lutefisk` | https://www.matprat.no/oppskrifter/tradisjon/lutefisk1/ | Julemat. Regnet om fra 4 til 5. Ertestuing fra Matprat. |
| 2026-12-19 | Risgrøt, `risgrot` | https://www.matprat.no/oppskrifter/familien/risgrot/ | Regnet om fra 4 til 5. Ikke julemat, kan komme i planen. |
| 2026-12-12 | Chili con carne med ris, `chili` (byttet oppskrift) | https://meny.no/oppskrifter/gryte/hjemmelaget-chili-con-carne | Erstatter Matprats oppskrift. Regnet om fra 4 til 5 porsjoner. Tørket chipotle kjøpes, resten av krydderne og kidneybønner ligger i standardskapet. |
| 2026-12-05 | Hummus med krydret kjøttdeig og aubergine, `hummus` | https://www.godt.no/oppskrifter/smaarett/7749/hummus-med-krydret-kjoettdeig | Regnet om fra 4 til 5 porsjoner. Mengde chili og brød står ikke i oppskriften. Tahini og granateplemolasse ligger i standardskapet (kjøpes på glass og varer lenge). |
| 2026-11-24 | Larb (laotisk kjøttsalat med svin), `larb` | https://detgladekjokken.no/oppskrift/thai-larb/ | Regnet om fra 4 til 5 porsjoner. Ingrediensene er hentet fra et skjermbilde av oppskriften. |
| 2026-11-24 | Lammetagine med rosiner og mandler, `lammetagine` | Kokeboka «The Food of Morocco» av Paula Wolfert, s. 372: «Lamb Tagine with Raisins and Almonds, Tiznit-Style» | For 5–6 personer, mengdene står som i boka. Fra et bilde av boksiden. Fremgangsmåten er skrevet om med egne ord (8 steg). Fantes ikke på nett. |
