- [Issues](#issues)
  - [Opprette et nytt issue](#opprette-et-nytt-issue)
  - [Knytte issues til pull requests](#knytte-issues-til-pull-requests)
- [Koden](#koden)
  - [Formattering](#formattering)
  - [Styling med LESS](#styling-med-less)
    - [BEM - Block, element, modifier](#bem---block-element-modifier)
  - [JavaScript og React](#javascript-og-react)
    - [Bruk ES2015+](#bruk-es2015)
    - [Videresend props](#videresend-props)
    - [Ikke rename DOM-props](#ikke-rename-dom-props)
    - [Legg til rette for ekstra klassenavn](#legg-til-rette-for-ekstra-klassenavn)
    - [TypeScript definition filer](#typescript-definition-filer)
    - [Andre ting](#andre-ting)
- [Testing](#testing)
- [Dokumentasjon](#dokumentasjon)
- [Versjonskontroll](#versjonskontroll)
  - [Commit-meldinger](#commit-meldinger)
  - [Pull requests](#pull-requests)
  - [Publisering](#publisering)

## Issues
Issues er ofte der snøballen begynner å rulle. Vi ønsker at feil, forslag, innspill, diskusjoner og alt som hører med i størst mulig grad kommer inn på denne måten. Hvis du ønsker å fikse noe det ikke allerede finnes et issue på, bør du vurdere å opprette et. På den måten unngår vi at flere jobber med samme sak, samtidig som andre bidragsytere og forvaltere har en oversikt. God kommunikasjon er gull verdt.

### Opprette et nytt issue
Klikk på "Issues" fanen. Dobbeltsjekk at issuet ikke eksisterer før du eventuelt klikker på "New Issue".

[[images/bidra-fra-issue-til-pr/001-new-issue-btn.png]]

Du vil få vil få presentert en mal på hvordan du best mulig kan beskrive ditt nye "issue". Det er veldig fint om du legger på relevante tagger og eventuelt assigner deg selv om det er du som skal gjøre ting. Du kan også merke andre bidragsytere. 

[[images/bidra-fra-issue-til-pr/002-new-issue-form.png]]

### Knytte issues til pull requests
Dersom det eksisterer eller du underveis oppretter en pull request er det fint om du kobler den sammen med ditt issue slik at den automatisk lukkes når pull requesten merges inn. Dette kan gjøres fra direkte fra issuet, men gir ofte mer mening å koble fra pull requesten (selv om det i praksis er det samme som skjer).

## Koden
For at vi alle skal kunne være mest mulig på samme linje, har vi et par oppfordringer og retningslinjer til hvordan ting bør gjøres. Leser og følger du disse retningslinjene allerede fra start, sparer både du og de som går gjennom koden mye tid!

### Formattering
Vi bruker [prettier](https://prettier.io/) til formatere koden vår (både JS og LESS). Det kjøres enten i editoren din eller manuelt på stagede endringer med ``npm run prettier``. Du kan sette opp ``prettier`` til å [kjøre i editoren din slik](https://prettier.io/docs/en/editors.html).

### Styling med LESS
Vi bruker [Less](http://lesscss.org/) som er et supersett av CSS. På tross av mulighetene dette åpner opp for, forsøker vi å ha et nøkternt forhold til hva vi bruker av funksjonalitet for å gjøre koden så leselig og fleksibel som mulig. I fremtiden er det kanskje noe helt annet som blir brukt. 

#### BEM - Block, element, modifier
For å unngå problematikk i forbindelse med [spesifisitet i CSS](https://css-tricks.com/specifics-on-css-specificity/), følger vi en konvensjon som heter [BEM](http://getbem.com/). Sett deg inn i reglene denne konvensjonen pålegger oss, slik at ny kode følger samme konvensjon som den eksisterende.

### JavaScript og React
React-komponentene i FFE har i stor grad automatiserte kodestandardssjekker gjennom linting. Allikevel er det et par mønstre vi oppfordrer til å følge for å øke gjenbrukbarheten av en komponent:

#### Bruk ES2015+
All koden vår transpileres før den eksporteres. Dette betyr at du trygt kan bruke nye features i JavaScript-språket som ikke støttes i alle nettlesere enda.

#### Videresend props
For å gjøre API-overflaten til en komponent så gjennomsiktig som mulig, oppforder vi til å videresende props til det underliggende DOM-elementet. Et eksempel kan være en knapp:

```jsx
const Button = ({ children, ...rest }) => (
    <button {...rest}>
        <span className="ffe-button__inner">{children}</span>
    </button>
);
```
Dette gjør at vi ikke trenger å endre komponenten hver gang vi trenger å legge til støtte for en property som bare skal videresendes til den underliggende DOM-noden.

##### Ikke rename DOM-props

For å unngå at APIene til komponentene våre vokser, anbefales det å ikke rename eksisterende DOM-props. Et eksempel
er aria-tags - ikke rename `aria-invalid` til `invalid` - bare send inn `aria-invalid` og videresend den propen til
riktig DOM-node.

##### Legg til rette for ekstra klassenavn

Mange applikasjoner har behov for å legge til ekstra stiler på visse komponenter. Derfor oppfordres det til å bruke
`classnames`-pakken til å tilrettelegge for ekstra klassenavn:

```javascript
import classNames from 'classnames';
const Button = ({ className, ...rest }) => (
    <button className={classNames('ffe-button', className)} {...rest} />
);
```

##### TypeScript definition filer

Noen av React-komponentene har typedefinisjoner for TypeScript. Dersom du endrer eksterne metoder eller properties
i en slik komponent må `index.d.ts` oppdateres tilsvarende slik at typene er i sync med JavaScript.

##### Andre ting

Dette er ikke en uttømmende liste. Om det kommer opp andre standarder som brukes på tvers i code reviews, ber vi om at
man sender inn et pull request til dette dokumentet som dokumenterer den for fremtidige lesere.

## Testing
Vi prøver å teste React-komponenter og JavaScript-utilities så godt som overhodet mulig. Har du oppdaget en bug, vennligst opprett en eller flere tester som bekrefter at feilen blir løst med din endring. Ser du andre test-muligheter som ikke er dekket, setter vi selvfølgelig pris på om du bidrar med disse også.

Tester burde i hovedsak dekke overflate-APIet til en komponent. Her burde full testdekning være ambisjonen. For interne mekanismer og hjelpefunksjoner så er ikke kravet like strengt.


## Dokumentasjon
Vi bruker [Styleguidist](https://react-styleguidist.js.org/) til å dokumentere komponentene våre, både med [JSDoc](http://usejsdoc.org/)
og eksempel-filer. Alle React-komponenter har sin egen `<KomponentNavn>.md` fil, hvor vi beskriver de mest vanlige
bruksscenarioene. Er du usikker på hvordan disse burde se ut, anbefaler vi deg å se på noen av de som eksisterer
allerede - f.eks. [ffe-core-react](./packages/ffe-core-react/src/typography) eller [ffe-buttons-react](./packages/ffe-buttons-react/src).

Noen komponenter er designet for mørke bakgrunnsfarger. Eksempelimplementasjoner kan vises på mørk bakgrunn i styleguiden ved å sende CSS-klassen `sb1ds-example-dark` med til kodeeksempelet som ligger i `<KomponentNavn>.md`, som en custom prop:

````
    ```js { "props": { "className": "sb1ds-example-dark" } }
    /* Kodeeksempel */
    ```
````

## Versjonskontroll
Når du har kommet så langt er det på tide å oppdatere versjonskontrollen med endringene dine. 

### Commit-meldinger
For litt inspirasjon rundt det å skrive gode commit-meldinger og holde loggen ryddig er talken [Deliberate Git av Stephen Ball](https://vimeo.com/72762735)
veldig god. Om du liker bedre å lese er talken publisert i [bloggformat her](http://www.rakeroutes.com/blog/deliberate-git/).

Commit-meldinger følger [conventional commits](https://conventionalcommits.org/)-formatet. Dette gjør vi for å automatisk
kunne generere endringslogger og nye versjonsnumre. På grunn av denne automatiske genereringen er det viktig at
hver commit kun endrer en pakke, og setter riktig "scope" (pakke) for hver commit.

Et eksempel på hvorfor dette er så viktig er hvis du gjør endringer i en pakke, og skriver commit-melding for denne, men
samtidig endrer en liten ting i én fil i en annen pakke, så vil også den andre pakken få tilsvarende version bump og
innhold i changelog.

Husk også at innholdet i commit-meldingen er det eneste innholdet vi får i changeloggen, så bruk litt tid på å beskrive
hva endringen din gjør og hvorfor. Om det er en breaking change så beskriv i commit-meldingen hvordan man migrerer fra
forrige versjon. Om det er en ny feature så beskriv hvordan man tar den i bruk.

Vi skriver commit-meldinger på engelsk.

Dette er lettest forklart med eksempler:

Hvis du skal fikse en bug i `ffe-core` f.eks., så kan commit-meldingen din se slik ut:

```bash
fix(ffe-core): Ensure paragraphs stack neatly in IE11

This version includes a fix to make sure paragraphs are not rendered
upside down in IE11.
```

Hvis du skal legge til en feature i `ffe-buttons-react` f.eks., så kan commit-meldingen din se slik ut:

```
feat(ffe-buttons-react): Add easter egg to ternary button

This version adds a konami code easter egg to ternary buttons, which
transforms them into small dinosaurs.

To use this new feature you need to give a button focus before typing
the Konami code `↑↑↓↓←→←→BA`.
```

Hvis du skal gjøre en breaking change i `ffe-icons-react` f.eks., så kan commit-meldingen din se slik ut
(legg spesielt merke til seksjonene merket med ```diff - skriv disse uten escaping med \\):

````
refactor(ffe-icons-react): Improve API

BREAKING CHANGE: Improve the API of ffe-icons-react.

This commit changes the API of the ffe-icons-react package to take
advantage of dead code eliminination and tree shaking in
Webpack >= 2.

Previously, you imported one and one icon from the corresponding
JSX file. Now all icons are available as named exports from the
root level of `ffe-icons-react`.

If you're using webpack@>=2.0.0,  please make the following changes
to migrate:

\```diff
- import ChevronIkon from '@sb1/ffe-icons-react/chevron-ikon';
- import FamilieIkon from '@sb1/ffe-icons-react/familie-ikon';
+ import { ChevronIkon, FamilieIkon } from '@sb1/ffe-icons-react';
\```

If you're not using a build tool that enables dead code elimination
and tree shaking, please make the following changes to migrate:

\```diff
- import ChevronIkon from '@sb1/ffe-icons-react/chevron-ikon';
- import FamilieIkon from '@sb1/ffe-icons-react/familie-ikon';
+ import ChevronIkon from '@sb1/ffe-icons-react/lib/chevron-ikon';
+ import FamilieIkon from '@sb1/ffe-icons-react/lib/familie-ikon';
\```

This API change allows for cleaner usage and better documentation.
````

For å dobbeltsjekke at du gjorde alt rett, har dette repoet en pre-commithook som sjekker meldingen med
[commitlint](https://github.com/marionebl/commitlint). Hvis ikke alt stemmer overens med det forventede formatet, vil
committen feile, og du vil bli bedt om å rette opp meldingen. Det gjør du med `git commit --amend`.

### Pull requests

Når du har gjort deg ferdig med koden din, er det på tide å be andre se på koden din. Push koden din til Github
og opprett en pull request. Det vil bli lagt til et par reviewers automatisk, men ta gjerne en titt på
git-loggen til koden / filen(e) du endret på, og legg til disse også. Tidligere bidragsytere har som regel god feedback
å komme med!

Før du lager en pull request kan det være lurt å ta en titt gjennom denne huskelisten:

-   Er koden så konsis og forståelig som mulig?
-   Har du lagt til et test-case som bekrefter at endringen fungerer?
-   Trenger endringen å dokumenteres?

Du kan merge dine egne pull requests, men vi ber om at du får endringene dine godkjent av minst 2 andre før du gjør det.
Dette er for å sikre oss mot regresjoner og bugs så godt vi kan.

Hvis du selv bidrar med tilbakemelding på en pull request, ber vi deg innstendig om å være både høflig og konstruktiv i
kommentarene dine.

### Publisering

Når en pull request blir merget, releaser Lerna (monorepo-verktøyet vårt) en ny versjon. `CHANGELOG.md` og
versjonsnummer i den relevante `package.json`-filen blir automatisk generert basert på commit-historikken.

