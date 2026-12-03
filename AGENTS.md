# Instrukser for KI-agenter

Den felles instruksen for alle KI-agenter ligger i plattformen:
**[Realfagsambassaden/Plattform/AGENTS.md](https://github.com/Realfagsambassaden/Plattform/blob/main/AGENTS.md)**. Les den før du gjør noe. Notasjonen følger [Plattform/NOTASJON.md](https://github.com/Realfagsambassaden/Plattform/blob/main/NOTASJON.md).

Det viktigste, kort:

- Endringer går via gren og pull request mot `main`. Alt på `main` publiseres automatisk.
- Hver side har `title`, `tema` og `undertema` øverst (se `tema.yml` i plattformen). Si «tema», ikke «emne» («emne» betyr institusjonens emne, f.eks. IFYA1000). Nivået settes for hele læreboka i plattformens `fag.yml`.
- **Begreper** (se `Plattform/AGENTS.md` §0): dette repoet er en **lærebok** (i koden «fag»). En **løype** er en lesevei for et emne, og et **kurs** er en undervisers semesteropplegg i studieappen. Ordet «fag» brukes bare i vanlig betydning.
- **Skriv kursnøytralt:** aldri «i dette faget», «i denne læreboka», «i kurset», «i pensum», «i kompendiet» eller «i forrige kapittel» på en innholdsside. Vis heller til nivå («På forkursnivå …», «På ingeniørnivå …»).
- **Bevegelsesmengde er starten på kraftbegrepet** (Bens beslutning 3. des. 2026), som i TRES-fysikken (`fysikk-forkurs`, kap. 4), men mer avansert: dynamikken åpner med $\vec p = m\vec v$ og kraft som endring av bevegelsesmengde, $\sum\vec F = \mathrm{d}\vec p/\mathrm{d}t$ (med $m\vec a$ som spesialtilfelle), og bevaringsloven utledes fra Newtons 2. og 3. lov i samme kapittel. Typer støt og energien i dem kommer etter arbeid og energi.
- **Rotasjon tas med der den hører hjemme** (Bens beslutning 3. des. 2026): rotasjonskinematikken står i kinematikken (2.5), rotasjonsdynamikken (kraftmoment, treghetsmoment, τ = Iα, rulling, statisk likevekt, dreieimpuls og spinnbevaring) i et eget kapittel rett etter dynamikken (mappa `03b-rotasjonsdynamikk`), og rotasjonsenergi, arbeid ved rotasjon og energibevaring med rulling i energikapitlet. Hvert kapittel viser tvillingen fra den rettlinjede bevegelsen. Dreieimpuls er ikke pensum i IFYA-emnene, men står i læreboka.
- Bare lærerens egne videoer (DrNormann). Mangler video: plassholder `<!-- video: kommer (videoer/<side-id>) -->`.
- KI-skrevet stoff merkes `<!-- tillegg: Claude -->`.
