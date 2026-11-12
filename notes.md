# Spiekbrief midterm semester 3

In sprint 13 werkte ik aan Your Tribe for Life: de squadpage en mijn profile card. In sprint 14 en 15 bouwden we met z'n drieën een tijdlijn en een quiz voor Teylers Museum, op het museumplatform van Q42. Daarnaast was ik de hele periode mentor van eerstejaars.

---

## Methodisch handelen

### 3.1.1 Richt in overleg projecten in volgens de development-lifecycle
**Portflow:** S13 Projectboard, S13 User stories, S14 Scrum team, S15 Retrospect

In sprint 14 was ik scrum master. Ik schreef de debriefing en stuurde die naar Q42, en we kregen in één keer [[akkoord](https://github.com/fdnd-agency/q42museumplatform/issues/1#issuecomment-5820798386)](https://github.com/fdnd-agency/q42museumplatform/issues/1#issuecomment-5820798386). Daarna schreef ik meteen de [[epic voor de quiz](https://github.com/fdnd-agency/q42museumplatform/issues/9)](https://github.com/fdnd-agency/q42museumplatform/issues/9) en de [[user story](https://github.com/fdnd-agency/q42museumplatform/issues/10)](https://github.com/fdnd-agency/q42museumplatform/issues/10). Ik maakte ook [[CONTRIBUTING](https://github.com/fdnd-agency/q42museumplatform/blob/dev/CONTRIBUTING.md)](https://github.com/fdnd-agency/q42museumplatform/blob/dev/CONTRIBUTING.md) aan, waarin we onze werkwijze vastlegden.

De quiz heb ik opgeknipt in losse taken: [[data ophalen](https://github.com/fdnd-agency/q42museumplatform/issues/21)](https://github.com/fdnd-agency/q42museumplatform/issues/21), [[vragen tonen](https://github.com/fdnd-agency/q42museumplatform/issues/22)](https://github.com/fdnd-agency/q42museumplatform/issues/22), [[styling](https://github.com/fdnd-agency/q42museumplatform/issues/35)](https://github.com/fdnd-agency/q42museumplatform/issues/35) en [[controleren zonder JavaScript](https://github.com/fdnd-agency/q42museumplatform/issues/36)](https://github.com/fdnd-agency/q42museumplatform/issues/36). Elke taak kreeg een eigen branch en PR ([[#34](https://github.com/fdnd-agency/q42museumplatform/pull/34)](https://github.com/fdnd-agency/q42museumplatform/pull/34), [[#38](https://github.com/fdnd-agency/q42museumplatform/pull/38)](https://github.com/fdnd-agency/q42museumplatform/pull/38), [[#39](https://github.com/fdnd-agency/q42museumplatform/pull/39)](https://github.com/fdnd-agency/q42museumplatform/pull/39)), en alle drie zijn gemerged. Het [[projectboard](https://github.com/orgs/fdnd-agency/projects/116)](https://github.com/orgs/fdnd-agency/projects/116) heeft WIP-limieten en een [[burn-up chart](https://github.com/orgs/fdnd-agency/projects/116/insights)](https://github.com/orgs/fdnd-agency/projects/116/insights).

Het board liep soms achter op het echte werk. Na de retro hebben we afgesproken het na elke stand-up samen na te lopen ([[03b5f44](https://github.com/fdnd-agency/q42museumplatform/commit/03b5f44)](https://github.com/fdnd-agency/q42museumplatform/commit/03b5f44)).

In sprint 13 maakte ik het [[squadboard](https://github.com/users/yassineAk1/projects/13)](https://github.com/users/yassineAk1/projects/13) en een [[epic](https://github.com/yassineAk1/your-tribe-for-life-squad-page/issues/16)](https://github.com/yassineAk1/your-tribe-for-life-squad-page/issues/16) waar de stories van het hele team onder hangen.

### 3.1.2 Combineert onderbouwd principes, standaarden en best practices
**Portflow:** S13 REST, S13 Layout & Components, S14 Styleguide, S14 Modular scale, S15 Component, S15 Composition, S15 Dry feedback, S15 Quiz zonder JS

Ik begin met semantische HTML, daarna CSS met tokens, en JavaScript komt er als verbetering bij. Als een webstandaard iets al kan, schrijf ik er geen JavaScript voor. Dat zie je terug in [[QuizQuestion](https://github.com/fdnd-agency/q42museumplatform/blob/dev/src/lib/molecules/QuizQuestion.svelte)](https://github.com/fdnd-agency/q42museumplatform/blob/dev/src/lib/molecules/QuizQuestion.svelte) en [[AnswerOption](https://github.com/fdnd-agency/q42museumplatform/blob/dev/src/lib/atoms/AnswerOption.svelte)](https://github.com/fdnd-agency/q42museumplatform/blob/dev/src/lib/atoms/AnswerOption.svelte). In [[PR #38](https://github.com/fdnd-agency/q42museumplatform/pull/38)](https://github.com/fdnd-agency/q42museumplatform/pull/38) haalde ik alle vaste kleuren uit de quiz en gebruik ik alleen nog tokens.

Ook in reviews let ik hierop:
- [[Tom](https://github.com/fdnd-agency/q42museumplatform/pull/28#issuecomment-6342355832)](https://github.com/fdnd-agency/q42museumplatform/pull/28#issuecomment-6342355832) gaf ik de kleuren die bij het definitieve design horen.
- [[Oumaima](https://github.com/fdnd-agency/q42museumplatform/pull/32/files)](https://github.com/fdnd-agency/q42museumplatform/pull/32/files) wees ik erop dat de CSS-reset globaal hoort.
- Bij [[HvA Barometer](https://github.com/fdnd-agency/hvanabarometer/issues/25)](https://github.com/fdnd-agency/hvanabarometer/issues/25) liet ik met een voorbeeld zien hoe commits en branches volgens de conventies moeten.

In sprint 13 schreef ik de [[HTML-conventies](https://github.com/yassineAk1/your-tribe-for-life-squad-page/blob/main/CONTRIBUTING.md)](https://github.com/yassineAk1/your-tribe-for-life-squad-page/blob/main/CONTRIBUTING.md) voor ons team.

Met de modular scale ging het minder goed. We vergeleken drie schalen, maar legden de keuze nooit vast in de tokens. Daar heb ik van geleerd dat een keuze pas telt als hij in de code staat.

### 3.1.3 Houdt rekening met eindgebruikers, valideert met testen en verwerkt testresultaten
**Portflow:** S13 Creative coding, S13 Code & Design Review W2, S15 Component, S15 Quiz zonder JS, S15 Code review in het team

Onze doelgroep is jong, kijkt vaak op de telefoon en wil niet wachten. Daarom laad ik alle vragen vooraf en controleert de browser het antwoord meteen.

Het ontwerp hebben we laten testen in de workshop over compositie. Khitam en Inez navigeerden door ons ontwerp en vertelden waar ze keken. Het focal point bleek niet duidelijk, en de achtergrondkleur van de vragen trok te veel aandacht. Daarop maakten we [[nieuwe mockups](https://www.figma.com/design/Pti5Tf5T3p58wragPZmL9Q/Q42?node-id=16-8)](https://www.figma.com/design/Pti5Tf5T3p58wragPZmL9Q/Q42?node-id=16-8).

Mijn code test ik bij elke PR:
- [[PR #34](https://github.com/fdnd-agency/q42museumplatform/pull/34)](https://github.com/fdnd-agency/q42museumplatform/pull/34): met een fout antwoord, een goed antwoord, zonder keuze en met alleen het toetsenbord
- [[PR #38](https://github.com/fdnd-agency/q42museumplatform/pull/38)](https://github.com/fdnd-agency/q42museumplatform/pull/38): met Verteller (met een video van de test) en in light en dark mode
- [[PR #39](https://github.com/fdnd-agency/q42museumplatform/pull/39)](https://github.com/fdnd-agency/q42museumplatform/pull/39): met JavaScript uit

Toen Tom in [[#34](https://github.com/fdnd-agency/q42museumplatform/pull/34#issuecomment-6545423264)](https://github.com/fdnd-agency/q42museumplatform/pull/34#issuecomment-6545423264) zag dat het gekozen antwoord slecht opviel, heb ik dat in #38 opgelost. Ik vroeg ook [[Jasin](https://github.com/fdnd-agency/q42museumplatform/pull/34#issuecomment-6637481122)](https://github.com/fdnd-agency/q42museumplatform/pull/34#issuecomment-6637481122) en [[Mohamed](https://github.com/fdnd-agency/q42museumplatform/pull/39#issuecomment-6637536535)](https://github.com/fdnd-agency/q42museumplatform/pull/39#issuecomment-6637536535), die niet in ons team zitten, om feedback.

In sprint 13 kregen we op de squadpage feedback van [[drie reviewers](https://github.com/yassineAk1/your-tribe-for-life-squad-page/issues/14)](https://github.com/yassineAk1/your-tribe-for-life-squad-page/issues/14).

Wat nog ontbreekt, is een test met kinderen uit de doelgroep zelf.

---

## Samenwerken

### 3.2.1 Organiseert samenwerking en signaleert verbeterpunten
**Portflow:** S13 teamafspraken, S13 Kampvuursessie, S14 Scrum team, S15 Retrospect

Als scrum master in sprint 14 hield ik elke lesdag een stand-up. Als ik zie dat iets beter kan, zeg ik dat en maak ik er een afspraak of een issue van:
- Tom was een keer niet bij de stand-up. Daarna heb ik hem via Teams bijgepraat en gevraagd of hij ergens hulp bij nodig had.
- Ik zag dat onze issues in het Engels waren en onze PR's niet. Toen heb ik voorgesteld de PR's ook in het Engels te schrijven.
- Tom wist niet goed onder welk issue zijn header viel. Ik heb hem geholpen het in een eigen issue te zetten.
- Voor de sprint review van 5 november zorgde ik dat de open PR's op tijd gemerged werden.

Mijn eigen PR's bouwen op elkaar voort, zodat elke review klein blijft.

In sprint 13 schreef ik de [[teamregels](https://github.com/yassineAk1/your-tribe-for-life-squad-page/blob/main/CONTRIBUTING.md)](https://github.com/yassineAk1/your-tribe-for-life-squad-page/blob/main/CONTRIBUTING.md), en ik reviewde en mergede de PR's van mijn teamgenoten.

### 3.2.2 Neemt verantwoording, benoemt teamresultaten en informeert belanghebbenden
**Portflow:** S14 Scrum team, S14 Sprint review, S15 Sprint review

**Q42 hield ik op de hoogte:**
- Eerst met de [[debriefing](https://github.com/fdnd-agency/q42museumplatform/issues/1#issuecomment-5820798386)](https://github.com/fdnd-agency/q42museumplatform/issues/1#issuecomment-5820798386).
- Na de sprint review van 8 oktober verwerkte ik de feedback en zette ik [[voor- en na-screenshots](https://github.com/fdnd-agency/q42museumplatform/issues/17#issuecomment-6295477369)](https://github.com/fdnd-agency/q42museumplatform/issues/17#issuecomment-6295477369) in het issue.
- De nieuwe mockups liet ik eerst door het team controleren. Daarna mailde ik ze naar Q42.
- Op de sprint review van 5 november lieten we de nieuwe mockups zien, en Q42 was er positief over ([[feedback in #33](https://github.com/fdnd-agency/q42museumplatform/issues/33)](https://github.com/fdnd-agency/q42museumplatform/issues/33)).

In mijn PR's schrijf ik ook op wat nog níét af is, met de vervolgissues erbij, zoals in [[#34](https://github.com/fdnd-agency/q42museumplatform/pull/34)](https://github.com/fdnd-agency/q42museumplatform/pull/34). Op mijn PR in sprint 13 schreef Mo dat hij [[erg tevreden was over mijn werkwijze](https://github.com/yassineAk1/your-tribe-for-life-squad-page/pull/32#issuecomment-5698367115)](https://github.com/yassineAk1/your-tribe-for-life-squad-page/pull/32#issuecomment-5698367115).

### 3.2.3 Kan omgaan met diversiteit en handelt respectvol
**Portflow:** S15 Mentorschap

De eerstejaars zitten allemaal op een ander niveau. Ik loop langs alle tafels en pas mijn uitleg per persoon aan ([[mentor-wiki](https://github.com/yassineAk1/mentor/wiki)](https://github.com/yassineAk1/mentor/wiki)). In mijn feedback begin ik met wat goed gaat. Zie de feedback aan [[Kevin](https://github.com/KevinZ2004/the-client-website/issues/9)](https://github.com/KevinZ2004/the-client-website/issues/9), [[Mika](https://github.com/mikahartono007/all-human-accessible-website/issues/25)](https://github.com/mikahartono007/all-human-accessible-website/issues/25) en [[over font-size](https://github.com/Crazeygruy/all-human-accessible-website/issues/21)](https://github.com/Crazeygruy/all-human-accessible-website/issues/21). Bij mijn teamgenoten doe ik hetzelfde, zoals in mijn [[review voor Oumaima](https://github.com/fdnd-agency/q42museumplatform/pull/32/files)](https://github.com/fdnd-agency/q42museumplatform/pull/32/files).

In sprint 13 schreef ik in onze teamregels dat we elkaar respectvol behandelen en rekening houden met elkaars capaciteiten. Bij de retro in sprint 15 was Tom er niet. Daarom hebben we het gesprek over de samenwerking uitgesteld tot het hele team erbij was.

Bij de header was niet duidelijk bij welk issue het werk hoorde. Dat lag niet alleen aan Tom: we hadden het als team niet afgesproken. Zulke afspraken wil ik voortaan eerder maken, tijdens de stand-up.

---

## Communiceren

### 3.3.1 Luistert, vat samen, verifieert en vraagt door tot een boodschap helder is
**Portflow:** S13 Code & Design Review W1 en W2, S13 Kampvuursessie, S14 Code & Design Review W1, S15 Code & Design Review W1, S15 Mentorschap, S14 Sprint review, S15 Code review in het team

Na de briefing heb ik alles samengevat in een [[debriefing](https://github.com/fdnd-agency/q42museumplatform/issues/1#issuecomment-5820779115)](https://github.com/fdnd-agency/q42museumplatform/issues/1#issuecomment-5820779115) en die teruggestuurd naar Q42, zodat we zeker wisten dat we hetzelfde bedoelden.

Bij de sprint review van 8 oktober vroeg ik door nadat Q42 een ontwerp had gekozen. Wat ze zeiden, zette ik als checklist in [[#17](https://github.com/fdnd-agency/q42museumplatform/issues/17)](https://github.com/fdnd-agency/q42museumplatform/issues/17). In de workshop over compositie luisterden we naar hoe Khitam en Inez door ons ontwerp navigeerden. Daar haalden we twee concrete punten uit.

Als mentor laat ik eerstejaars eerst uitleggen waar ze vastzitten ([[mentor-wiki](https://github.com/yassineAk1/mentor/wiki)](https://github.com/yassineAk1/mentor/wiki)). Toen Tom dacht dat de quiz niet met het toetsenbord werkte, vroeg ik hem het met de pijltjestoetsen te proberen en te laten weten of het lukte ([[#34](https://github.com/fdnd-agency/q42museumplatform/pull/34#issuecomment-6545423264)](https://github.com/fdnd-agency/q42museumplatform/pull/34#issuecomment-6545423264)).

### 3.3.2 Brengt ontwerpkeuzes, eigen ideeën en producten overtuigend over
**Portflow:** S14 Code & Design Review W1, S14 Design Critique, S14 Sprint review, S15 Code review in het team

Op de sprint review van 8 oktober presenteerden we twee ontwerpen. Q42 koos het strakke ontwerp met de jaartallenband. Dat werkt beter op mobiel en elk museum kan het zelf vullen. Op 5 november lieten we de nieuwe mockups uit de compositieworkshop zien en legden we uit dat het focal point nu duidelijker is. Dat viel goed bij Q42.

In reviews leg ik mijn keuzes uit:
- Aan [[Tom](https://github.com/fdnd-agency/q42museumplatform/pull/28#issuecomment-6342355832)](https://github.com/fdnd-agency/q42museumplatform/pull/28#issuecomment-6342355832) liet ik per onderdeel zien welke kleur bij het definitieve design hoort.
- In [[#34](https://github.com/fdnd-agency/q42museumplatform/pull/34#issuecomment-6545423264)](https://github.com/fdnd-agency/q42museumplatform/pull/34#issuecomment-6545423264) legde ik uit waarom Tab niet langs elk antwoord gaat: zo werken radiobuttons standaard.

Mijn eerste mockups staan in [[#15](https://github.com/fdnd-agency/q42museumplatform/issues/15#issuecomment-6291754917)](https://github.com/fdnd-agency/q42museumplatform/issues/15#issuecomment-6291754917).

Bij de Design Critique merkte ik dat ik vooral vertelde wat er op het scherm stond en niet waarom. Nu probeer ik bij elk onderdeel een reden te geven.

### 3.3.3 Documenteert op professionele wijze en bespreekt voortgang binnen het team
**Portflow:** S13 teamafspraken, S14 Scrum team, S14 Datamodel, S15 Quiz zonder JS, S15 Code review in het team

Ik schrijf een PR zo dat iemand hem later nog snapt zonder dat ik erbij ben: wat er verandert, hoe ik heb getest en hoe je hem reviewt ([[#34](https://github.com/fdnd-agency/q42museumplatform/pull/34)](https://github.com/fdnd-agency/q42museumplatform/pull/34), [[#38](https://github.com/fdnd-agency/q42museumplatform/pull/38)](https://github.com/fdnd-agency/q42museumplatform/pull/38), [[#39](https://github.com/fdnd-agency/q42museumplatform/pull/39)](https://github.com/fdnd-agency/q42museumplatform/pull/39)). Mijn issues hebben context, doelen, taken en acceptatiecriteria ([[#35](https://github.com/fdnd-agency/q42museumplatform/issues/35)](https://github.com/fdnd-agency/q42museumplatform/issues/35), [[#36](https://github.com/fdnd-agency/q42museumplatform/issues/36)](https://github.com/fdnd-agency/q42museumplatform/issues/36), [[#37](https://github.com/fdnd-agency/q42museumplatform/issues/37)](https://github.com/fdnd-agency/q42museumplatform/issues/37)).

Verder documenteerde ik:
- het [[datamodel met wat me opviel](https://github.com/fdnd-agency/q42museumplatform/issues/25#issuecomment-6549869515)](https://github.com/fdnd-agency/q42museumplatform/issues/25#issuecomment-6549869515)
- de [[verwerkte feedback met voor en na](https://github.com/fdnd-agency/q42museumplatform/issues/17#issuecomment-6295477369)](https://github.com/fdnd-agency/q42museumplatform/issues/17#issuecomment-6295477369)
- in sprint 13 de [[bron en mijn keuzes bij creative coding](https://github.com/yassineAk1/your-tribe-for-life-squad-page/issues/30#issuecomment-6548768757)](https://github.com/yassineAk1/your-tribe-for-life-squad-page/issues/30#issuecomment-6548768757)

[[CONTRIBUTING](https://github.com/fdnd-agency/q42museumplatform/blob/dev/CONTRIBUTING.md)](https://github.com/fdnd-agency/q42museumplatform/blob/dev/CONTRIBUTING.md) heb ik aangemaakt en later een inhoudsopgave gegeven.

Voortgang bespreken we bij de stand-up op elke lesdag. Wie er niet is, spreek ik via Teams aan. In de retro keken we samen naar de [[burn-up chart](https://github.com/orgs/fdnd-agency/projects/116/insights)](https://github.com/orgs/fdnd-agency/projects/116/insights).

---

## Probleemoplossend vermogen

### 3.4.1 Analyseert een vraag, signaleert knelpunten en kiest onderbouwd een oplossingsrichting
**Portflow:** S13 User stories, S14 Datamodel, S14 PE-onderzoek, S15 Composition

In de debriefing stond dat het controleren van een antwoord geen wachttijd mocht hebben. Daarom staan alle vragen al op de pagina en controleert de browser het antwoord. Omdat de quiz ook zonder JavaScript moet werken, kwam er een form action bij als terugval.

Bij het datamodel vond ik drie knelpunten in de data ([[#25](https://github.com/fdnd-agency/q42museumplatform/issues/25#issuecomment-6549869515)](https://github.com/fdnd-agency/q42museumplatform/issues/25#issuecomment-6549869515)). Een daarvan zorgde ervoor dat mijn quiz één vraag miste. Het model tekende ik met hulp van AI, en pas nadat ik de fetch al had gebouwd. Toen ik het naast de echte data legde, vond ik het probleem. Volgende keer teken en controleer ik het datamodel eerst.

In de compositieworkshop zagen we dat het focal point niet duidelijk was en dat de achtergrond van de vragen te veel aandacht trok. Daar kozen we de richting voor de nieuwe mockups op.

Feedback op mijn quiz zette ik in losse issues, zodat één PR niet te groot werd. Bij [[Prologg](https://github.com/fdnd-agency/prologg/issues/250)](https://github.com/fdnd-agency/prologg/issues/250) vroeg ik door op hun ontbrekende datamodel.

### 3.4.2 Schetst om gedachten en processen te verkennen, abstracte begrippen over te brengen en de oplossingsrichting inzichtelijk te maken
**Portflow:** S14 Datamodel, S14 Sprint review, S15 Composition

In [[mijn mockups](https://github.com/fdnd-agency/q42museumplatform/issues/15#issuecomment-6291754917)](https://github.com/fdnd-agency/q42museumplatform/issues/15#issuecomment-6291754917) tekende ik de quizstates (fout, goed en uitgeklapt), met pijlen naar waar ze in de tijdlijn horen. Zo was duidelijk wat ik ging bouwen voordat ik begon.

In de compositieworkshop tekenden we ons ontwerp als wireframe op het bord. Na de feedback maakten we [[nieuwe mockups](https://www.figma.com/design/Pti5Tf5T3p58wragPZmL9Q/Q42?node-id=16-8)](https://www.figma.com/design/Pti5Tf5T3p58wragPZmL9Q/Q42?node-id=16-8), die we op de sprint review lieten zien.

Het [[datamodel](https://github.com/fdnd-agency/q42museumplatform/issues/25#issuecomment-6549869515)](https://github.com/fdnd-agency/q42museumplatform/issues/25#issuecomment-6549869515) heb ik uitgetekend om te snappen hoe de data in elkaar zit. Voor de sprint review van 8 oktober zetten we twee ontwerpen naast elkaar, zodat Q42 kon kiezen.

Zo werkt mijn quiz:

```
Directus → load (+page.server.js) → +page.svelte → Quiz → QuizQuestion → AnswerOption

Klik op Controleer:
  met JS    → preventDefault → chosenKey in de browser → uitleg (geen request)
  zonder JS → POST ?/checkAnswer → action → form → checkedKey → zelfde uitleg
```

### 3.4.3 Bedenkt en implementeert complexe frontend code en gebruikt daarbij tools en frameworks
**Portflow:** S13 REST, S13 Creative coding, S13 Layout & Components, S15 Component, S15 Quiz zonder JS

De quiz bestaat uit drie componenten: [[AnswerOption](https://github.com/fdnd-agency/q42museumplatform/blob/dev/src/lib/atoms/AnswerOption.svelte)](https://github.com/fdnd-agency/q42museumplatform/blob/dev/src/lib/atoms/AnswerOption.svelte), [[QuizQuestion](https://github.com/fdnd-agency/q42museumplatform/blob/dev/src/lib/molecules/QuizQuestion.svelte)](https://github.com/fdnd-agency/q42museumplatform/blob/dev/src/lib/molecules/[Quiz](https://github.com/fdnd-agency/q42museumplatform/blob/dev/src/lib/organisms/Quiz.svelte)Question.svelte) en [Quiz](https://github.com/fdnd-agency/q42museumplatform/blob/dev/src/lib/organisms/Quiz.svelte). Alleen het gekozen antwoord is state. Of het antwoord gegeven is, of het goed is en welke tekst je ziet, wordt daar allemaal uit afgeleid. Zo kan niets uit sync raken.

Zonder JavaScript stuurt de [[form action](https://github.com/fdnd-agency/q42museumplatform/blob/dev/src/routes/%2Bpage.server.js)](https://github.com/fdnd-agency/q42museumplatform/blob/dev/src/routes/%2Bpage.server.js) de gekozen letter terug, en daarna werkt alles hetzelfde. Light mode staat in [[#38](https://github.com/fdnd-agency/q42museumplatform/pull/38)](https://github.com/fdnd-agency/q42museumplatform/pull/38).

In sprint 13 maakte ik:
- de [[detailpagina](https://github.com/yassineAk1/your-tribe-for-life-squad-page/pull/32)](https://github.com/yassineAk1/your-tribe-for-life-squad-page/pull/32), waar de foto terugvalt van avatar naar mugshot naar een placeholder
- de [[achtergrond met CSS-animatie](https://github.com/yassineAk1/your-tribe-for-life-squad-page/blob/main/src/lib/Background.svelte)](https://github.com/yassineAk1/your-tribe-for-life-squad-page/blob/main/src/lib/Background.svelte)
- mijn profile card, waarin ik de data ophaalde met de [[Directus SDK](https://github.com/yassineAk1/your-tribe-for-life-profile-card/blob/main/src/lib/directus.js)](https://github.com/yassineAk1/your-tribe-for-life-profile-card/blob/main/src/lib/directus.js)

---

## Lerend vermogen

### 3.5.1 Volgt aangeboden internationale ontwikkelingen in het vakgebied en maakt onder begeleiding keuzes over eigen ontwikkeling
**Portflow:** S15 Component as a building block, S15 Mentorschap

Nieuwe ontwikkelingen gebruik ik als ze echt iets oplossen:
- **Atomic Design** van Brad Frost leerden we in een workshop. We legden het [[vast in CONTRIBUTING](https://github.com/fdnd-agency/q42museumplatform/blob/dev/CONTRIBUTING.md)](https://github.com/fdnd-agency/q42museumplatform/blob/dev/CONTRIBUTING.md) en ik bouwde de quiz ermee op.
- **Nieuwe CSS:** in [[AnswerOption](https://github.com/fdnd-agency/q42museumplatform/blob/dev/src/lib/atoms/AnswerOption.svelte)](https://github.com/fdnd-agency/q42museumplatform/blob/dev/src/lib/atoms/AnswerOption.svelte) gebruik ik `:has()` om het gekozen antwoord te stijlen zonder JavaScript, en ik gebruik native CSS-nesting.
- **Svelte 5:** ik werk met runes, en sinds Svelte 5.25 mag je een `$derived` tijdelijk overschrijven. Dat gebruik ik in de quiz.
- **In mijn mentorfeedback:** aan [[Kevin](https://github.com/KevinZ2004/the-client-website/issues/9)](https://github.com/KevinZ2004/the-client-website/issues/9) legde ik WCAG 1.4.10 Reflow uit, en `dvh` en `clamp()`.
- **Browserverschillen:** ik ontdekte dat Safari `:focus-visible` anders afhandelt dan andere browsers ([[#34](https://github.com/fdnd-agency/q42museumplatform/pull/34#issuecomment-6768351632)](https://github.com/fdnd-agency/q42museumplatform/pull/34#issuecomment-6768351632)).

Bij het mentorschap koos ik met feedback van de docent en de eerstejaars mijn verbeterpunten ([[mentor-wiki](https://github.com/yassineAk1/mentor/wiki)](https://github.com/yassineAk1/mentor/wiki)):
- reviews doen tijdens de les
- de squad leader op de hoogte houden
- vaker terugkomen bij studenten die ik al geholpen heb

### 3.5.2 Maakt aangeboden en zelf gevonden materie eigen, deelt ervaring in de tribe en leert van anderen
**Portflow:** S13 Creative coding, S14 Design Critique, S14 PE-onderzoek, S15 Mentorschap

Bij creative coding nam ik een voorbeeld dat met een canvas werkte en bouwde ik het om naar een CSS-animatie. Atomic Design en form actions heb ik me eigen gemaakt door ze in de quiz toe te passen.

Wat ik weet, deel ik met eerstejaars. Ze leerden van mij onder andere een header met sections, een logo centreren en `clamp()` voor tekstgroottes ([[mentor-wiki](https://github.com/yassineAk1/mentor/wiki)](https://github.com/yassineAk1/mentor/wiki)). In mijn reviews link ik naar bronnen, zoals de workshop in [[#32](https://github.com/fdnd-agency/q42museumplatform/pull/32/files)](https://github.com/fdnd-agency/q42museumplatform/pull/32/files) en MDN bij [[font-size](https://github.com/Crazeygruy/all-human-accessible-website/issues/21)](https://github.com/Crazeygruy/all-human-accessible-website/issues/21).

Zelf leerde ik veel van anderen:
- van Khitam en Inez in de compositieworkshop
- van de code review van Joost in sprint 13 ([[#33](https://github.com/yassineAk1/your-tribe-for-life-squad-page/issues/33)](https://github.com/yassineAk1/your-tribe-for-life-squad-page/issues/33))
- van de design critique op SnappThis
- van de reviewers buiten ons team die ik om feedback vroeg

### 3.5.3 Kent eigen capaciteiten en beperkingen, waardeert het vermogen van anderen en maakt dit bespreekbaar
**Portflow:** S13 Kampvuursessie, S15 Mentorschap

In mijn [[mentor-wiki](https://github.com/yassineAk1/mentor/wiki)](https://github.com/yassineAk1/mentor/wiki) legde ik per taak mijn eigen beeld naast wat de eerstejaars over mij zeiden. Daar kwam uit dat ik goed ben in problemen oplossen en HTML en CSS uitleggen. Ik geef soms te snel het antwoord in plaats van uit te leggen waarom, en ik doe te weinig reviews in hun issues.

In sprint 13 kreeg ik van mijn team als [[top](https://github.com/yassineAk1/your-tribe-for-life-squad-page/blob/main/LEARNINGS.md)](https://github.com/yassineAk1/your-tribe-for-life-squad-page/blob/main/LEARNINGS.md) dat ik creatief en probleemoplossend ben. Mijn tip was om sneller te reageren op Teams.

Ik weet ook wat anderen beter kunnen. Oumaima houdt afspraken en issues beter bij dan ik; zij zette de afspraken uit de retro in CONTRIBUTING. Ik werk op Windows, dus ik heb haar gevraagd mijn quiz in Safari te testen.

---

## Technische toelichting

**SvelteKit tegenover React en Next.js**
Svelte is een compiler. Je componenten worden bij het builden gewone JavaScript die de DOM direct aanpast, zonder virtual DOM. Daardoor gaat er minder JavaScript naar de browser. SvelteKit is het framework eromheen, zoals Next.js dat is voor React: routing, server-side rendering, `load` en form actions. Q42 werkt met Next.js en Tailwind. Componenten, props en data ophalen op de server werken daar hetzelfde.

**Runes**
- `$props` is wat een component binnenkrijgt.
- `$state` is een waarde die kan veranderen.
- `$derived` is een waarde die je berekent uit andere waarden, en die vanzelf opnieuw rekent.
- `$effect` is voor bijwerkingen, zoals iets met de DOM of een timer.

In de quiz verandert alleen `chosenKey`. `isAnswered`, `isCorrect` en `status` worden daaruit afgeleid. Waarden uitrekenen in een `$effect` geeft een extra update en kan zelfs een loop veroorzaken, daarom gebruik ik `$derived`. `onMount` draait één keer. `$effect` draait opnieuw zodra iets waar hij van afhangt verandert.

Sinds Svelte 5.25 mag je een `$derived` tijdelijk overschrijven. `chosenKey` begint met de letter die de server terugstuurt, voor als JavaScript uit staat. Klik je met JavaScript op Controleer, dan wordt hij overschreven. Met `tick()` wacht ik tot de uitleg op de pagina staat, en daarna scrolt de pagina ernaartoe.

**Form actions, en waarom geen `use:enhance`**
Het formulier stuurt met `method="POST"` naar `?/checkAnswer`, en de knop stuurt het id van de vraag mee. De action stuurt terug welk antwoord gekozen is, via `form` naar Quiz en dan naar QuizQuestion.

`use:enhance` doet nog steeds een request naar de server. Volgens de debriefing mocht controleren geen wachttijd hebben, en alle vragen staan al op de pagina. Daarom controleert de browser het antwoord zelf. Alleen als JavaScript uit staat, vangt de action het op.

**Server-side rendering en `load`**
`load` in `+page.server.js` draait alleen op de server. Hij haalt de tijdlijn en de vragen tegelijk op met `Promise.all`, en vraagt alleen de velden op die nodig zijn. De browser krijgt kant-en-klare HTML, en daarna maakt hydration de pagina interactief.

**Routing**
De mappen in `src/routes` zijn de URL's. `+page.svelte` is de pagina, `+page.server.js` draait op de server en `+layout.svelte` geldt voor alle pagina's. In de squadpage is `[id]` in `person/[id]` een dynamische parameter. Joost tipte om de naam als slug te gebruiken, omdat de URL dan leesbaarder is.

**Progressive enhancement**
- **HTML:** het formulier met radiobuttons, `required` en een POST werkt altijd.
- **CSS:** zorgt voor de opmaak en de states.
- **JavaScript:** maakt het sneller, omdat je zonder herladen ziet of je antwoord goed is, en de pagina naar de uitleg scrolt.

Zonder JavaScript blijft nu alleen het laatst gecontroleerde antwoord staan. Dat los je op door de eerder gekozen antwoorden mee te sturen.

**Een webstandaard in plaats van JavaScript**
- Radiobuttons bedien je standaard al met de pijltjestoetsen.
- `required` laat de browser zelf om een antwoord vragen.
- `<output>` wordt voorgelezen als de inhoud verandert.
- `:has(input:checked)` stijlt het gekozen antwoord.
- `prefers-color-scheme` regelt light mode.
- In sprint 13 koos ik daarom ook een CSS-animatie in plaats van een canvas.

**DRY, tokens en pseudo-private custom properties**
De kleuren staan als tokens in `style.css`. In AnswerOption verwijzen variabelen die met `--_` beginnen naar die tokens, bijvoorbeeld `--_border-color`, en alle regels gebruiken alleen die variabelen. Voor light mode wisselt de media query alleen de variabelen. Elke regel staat er dus maar één keer.

**RAPPE**
RAPPE staat voor Responsive, Accessibility, Performance en Progressive Enhancement. Accessibility testte ik met het toetsenbord, Verteller en contrast, en progressive enhancement met JavaScript uit. De browsers waren Chrome en Brave, en Safari via mijn team. Performance, responsive en het testen op echte devices staan nog open.

**Responsive en mobile first**
Bij mobile first schrijf je de basis-CSS voor kleine schermen en voeg je met `min-width` dingen toe voor grotere schermen. In de squadpage staat alles op de detailpagina eerst onder elkaar, en vanaf 576px naast elkaar. Bij de header en hero van Tom verandert de indeling op 48rem. De quiz is met flex opgebouwd, zodat hij meeschaalt.

**States**
De quiz heeft drie states: nog niet beantwoord, goed en fout. Een loading state is niet nodig, omdat de vragen vooraf geladen worden. Wat nog ontbreekt, is een error state en een empty state voor als Directus niet reageert. Dat kan met een `try/catch` in `load` en een melding als er geen vragen zijn.

**Het datamodel**
Een exhibit heeft secties en quizvragen, en een vraag hangt ook aan een sectie. Creators hangen veel-op-veel aan exhibits. Wat me opviel:
- Een vraag heeft twee velden voor de sectie: `exhibit_section_id` en `exhibit_section`. Bij vraag 1 was alleen het tweede ingevuld, waardoor die vraag uit de quiz viel.
- Een vraag hangt zowel aan een exhibit als aan een sectie.
- `sources` is overal leeg.

**Library of fetch**
In de profile card gebruikte ik de Directus SDK. Die heeft handige functies, maar is wel een extra dependency. Voor een simpele GET met `fields` en `filter` is fetch genoeg, en die zit al in de browser.

**Atomic Design**
- AnswerOption is een atom.
- QuizQuestion is een molecule.
- Quiz is een organism.

De quiz-componenten worden geëxporteerd via `$lib/index.js`. De quiz krijgt zijn vragen als prop, dus een ander museum kan hem ook gebruiken.

**Toegankelijkheid**
Door fieldset en legend leest een screenreader de vraag samen met de antwoorden voor. Of je antwoord goed of fout is, zie je niet alleen aan de kleur, maar ook aan de tekst en de uitleg. Safari zet `:focus-visible` niet aan als je de pijltjestoetsen gebruikt, daarom gebruik ik `:focus`.

**Hoe ik AI gebruik**
AI gebruik ik bij onderzoek en om dingen uit te tekenen, en ik controleer de uitkomst altijd zelf:
- Het datamodel tekende ik met AI. Daarna legde ik het naast de echte data in Directus, en zo vond ik het dubbele sectieveld.
- Het onderzoek naar progressive enhancement begon met een prompt. Wat eruit kwam, heb ik nagekeken in de code van de sites.

---

## Reflectie

Ik bouwde de quiz eerst een week op één branch en opende pas daarna een PR. Daarom zie je mijn werk laat in de repo. Daarna heb ik het opgeknipt in kleine PR's die op elkaar voortbouwen. Voortaan open ik eerder een PR.

Mijn grootste leerpunt is progressive enhancement. Controleren zonder JavaScript had in de eerste versie moeten zitten. Nu kostte het een extra issue en een extra PR.

Ik ben trots op de quiz. Hij controleert direct, werkt zonder JavaScript, is toegankelijk en kan ook door andere musea gebruikt worden. Ik ben ook blij met de debriefing, die in één keer akkoord kreeg, en met hoe het ontwerp beter werd door de feedback uit de compositieworkshop.