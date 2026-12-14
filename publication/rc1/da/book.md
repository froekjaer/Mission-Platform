# Mission Platform V2
## Implementering og afprøvning af ansvarligt samarbejde

**V2 RC1 – dansk forsknings- og læseudgave · 14. december 2026**

V2 gør Mission Platform til kandidat for implementering og eksperimentel afprøvning af Collaborative Intelligence. Normativ betydning tilhører Mission Framework. Den eksisterende Foundation 0.2 er et dokumentationsdrevet arkitekturudkast, ikke en produktionsgaranti.

# 1. Fra arkitektur til afprøvning

Missionen er det virkelige formål, ikke softwaren. V2 foreslår målbare arbejdsgange med eksplicit formål, mandat, roller, opgave, kontekst, usikkerhed, handling og uafhængigt observeret resultat. Genbrug eksisterende Mission Reference Model, Mission Meta Model og arkitekturbeslutninger frem for at skabe en konkurrerende Mission Core.

# 2. AI til deltagelse og udfoldelse på egne præmisser

Mission Platform skal som kandidat undersøge, om den tekniske arkitektur kan understøtte mennesker, der ønsker at lære, arbejde, bidrage eller udfolde sig, men midlertidigt eller varigt ikke kan arbejde på en konventionel fuldtidsrytme. Både fysiske og psykiske forhold kan påvirke den tilgængelige kapacitet.

| Designkandidat | Handling og grænse |
|---|---|
| Fleksible aktiviteter | Små, frivillige arbejdsbidrag; individuelle frister, pauser og asynkron overdragelse uden tab af tilstand |
| Støtte til kompetencer | Valgfrie tilgængelige hjælpemidler, overskuelige forklaringer, faglig vejledning og mentorstøtte |
| Personlig koordinering | Genfind kontekst, prioriter sammen med personen og minimer unødig administration; personen kan ændre planen |
| Kontrol og afgrænsning | Adskil forslag fra mandat og udførelse; stop, tilbagekaldelse og klagevej |
| Dataminimering | Registrér valgte præferencer, ikke diagnoser som standard; ingen helbreds- eller arbejdsevneprofilering |

En arbejdsgang må ikke automatisk tolke output eller tidsstempler som arbejdsevne, produktivitet eller krav om mere arbejde. Deltagelsesdata må ikke bruges til visitering, rekrutteringsrangering eller vurdering af sociale ydelser. Forskning med mennesker skal særskilt afklares etisk; ingen nødvendig støtte må fjernes. Den enkelte kan vælge hvile eller andre aktiviteter som mål.

## Danmark: deltagelse på egne præmisser

Den danske tilgang skal bygge på den enkeltes selvbestemmelse, ansvarlige arbejdspladser, tillidsfuldt samarbejde og stærke faglige kompetencer. Danmark har forskellige arbejdspladser, kommuner, arbejdsmarkedets parter, uddannelsesinstitutioner og civilsamfund. Deres forskellige interesser skal inddrages; tillid og konsensus må ikke antages. Mennesker med egne erfaringer med fysisk eller psykisk funktionsnedsættelse skal have reel medbestemmelse, også når det udfordrer organisatoriske ønsker.

VIVE's undersøgelse *Handicap og beskæftigelse 2025* angiver, at 57 procent af de 16–64-årige med handicap var i beskæftigelse i 2025, mod 85 procent blandt de 16–64-årige uden handicap. Det er en beskrivende forskel, ikke en effekt af AI; grupperne er forskellige, og tallene viser ikke, hvor mange der ønsker eller kan arbejde på fuld tid.

**Midlertidige og varige udfordringer skal adskilles.** Ved midlertidig sygdom kan målet være at bevare relationen til arbejdspladsen eller vende gradvist tilbage, hvor det er relevant. Ved en varig begrænsning kan en stabil, mindre eller anderledes rolle være personens foretrukne mål; fuldtid er ikke en norm for succes. Psykiske, fysiske, sensoriske og kognitive barrierer kan optræde sammen og variere fra dag til dag.

Danmark har allerede relevante muligheder. De bør være sammenligningsgrundlag og samarbejdspartnere, ikke erstattes af AI:

- Ordinær deltid og arbejdspladstilpasning efter aftale; borger.dk beskriver også delvis raskmelding i et sygedagpengeforløb, når betingelserne er opfyldt.
- Fleksjob er en eksisterende ansættelsesform for borgere med væsentligt og varigt nedsat arbejdsevne, som kommunen vurderer efter de gældende betingelser. Det er ikke en ordning, V2 kan visitere til.
- STAR beskriver handicapkompenserende muligheder som personlig assistance og hjælpemidler, herunder arbejdspladsindretning. AI kan være et supplerende værktøj at undersøge; det er ikke ensbetydende med ret til et bestemt hjælpemiddel.
- AMU og individuel kompetencevurdering kan, for relevante målgrupper, understøtte faglig efteruddannelse og synliggøre kompetencer fra både uddannelse og praksis.

Det er ikke juridisk rådgivning. Hver deltagers situation, ansættelsesforhold, aflønning, forsikring, eventuelle ydelser og databehandling skal afklares med kompetente danske parter før en virkelig ordning. Forskningen må ikke anvendes til visitation, helbredsprofilering, pensionsvurdering eller krav om at øge arbejdstiden. Retten til støtte, hvile og fravalg er uafhængig af deltagelse.


# 3. Tillid og lokal udførelsesautoritet

Den eksisterende Foundation 0.2 anvender Trust som en central arkitekturegenskab. Sikkerhed, tilgængelighed, pålidelighed, genopretning og lokale missioners autonomi skal vurderes i den faktiske kontekst. Fejl i WAN, cloud eller centrale AI-tjenester må ikke i sig selv afbryde selvstændige essentielle lokale missioner under deres gældende sikkerhedsregler.

Headend anmoder; edge beslutter og udfører. Signerede Action Requests hentes kontrolleret af edge, hvor identitet, mandat, gyldighed, mål og aktuel lokal tilstand vurderes. En gyldig signatur gør ikke en handling sikker at udføre nu. Ingen transparent indgående kommandovej. Telemetri, hændelser og evidens går ud under edge-policy. Device Adapters har afgrænset adgang og kan ikke omgå lokal policy.

# 4. Kontinuitet, delegation og kompetencer

Bevar opgavens formål, ejer, version, adgangsgrænse, resultat og uafsluttede forhold. Vurder, hvem eller hvilket AI-workflow der bedst kan udføre en opgave inden for valgte begrænsninger, baseret på observeret kompetence og samlet omkostning. Ingen router må give sig selv større mandat. Test mod en enkel opgavefordeling og en stærk konventionel metode.

Studie B skal sammenligne samme legitime handlinger, kumulative ressourcegrænser, replay, tid, tilbagekaldelse og genopretning med modne kontroller. Det kræver fælles kontrakter og uafhængig paritetsvurdering. Lokale syntetiske fixtures beviser ikke distribueret korrekthed eller arbejde udført i produktion.

# 5. Virkelighedsforankret drift

Studie D bør teste, om den uafhængige observation opdager en forskel mellem et positivt dashboard og en svigtende faktisk service, uden også at afvise legitim succes. Evaluer korrektion, sikker gendannelse, arbejdsbyrde og falske afvisninger mod en moden driftsprocedure ved lige informationsadgang. Kun simulerede eller autoriserede laboratorieforløb under kandidatdesignet.

Kontrollerede opdateringer omfatter artefakt, mål, integritet, kompatibilitet, aktuel missionstilstand, autorisation, observation og gendannelse. En signeret opdatering kan stadig være uegnet i situationen. Lokale observationer må ikke gøres til generelle påstande uden undersøgelse.

# 6. Danske pilotmiljøer og ansvar

Et dansk forskningsforløb kan med frivilligt aftalt deltagelse afprøve en tilgængelig, asynkron arbejdsopgave eller læringsaktivitet i en virksomhed, en forening eller et uddannelsesmiljø. Mål personens egen oplevelse, adgang, indflydelse, efterarbejde, restitution, byrder hos kolleger og faktisk resultat. Sammenlign med eksisterende tilgængelig støtte, ikke en kunstigt svag kontrol. V2 giver ingen arbejdsgiver, kommune eller platform ret til ekstra data eller nye produktionshandlinger. Generiske fund sendes tilbage til CI og eventuelt Framework Findings; lokale detaljer forbliver hos implementeringen.

RC1 er vejledning til forsknings- og designarbejde. Ingen kanonisk ændring, operationel godkendelse eller valideret inklusionseffekt følger af læseudgaven.


## Dansk pilotoplæg: DK-PILOT-01

[Læs det fælles danske pilotoplæg](https://froekjaer.github.io/collaborative-intelligence/da/pilot/). Mission Platform kan under særskilt mandat afprøve syntetiske scenarier med pauser, overdragelse, rettelse af AI-fejl, tilbagekaldelse, afgrænset adgang og uafhængig udfaldskontrol. Ingen menneskeforsøg, rå persondata, drift eller personalevurdering er godkendt af oplægget.

# Kilder og videre læsning

- [Platform baseline](https://github.com/froekjaer/Mission-Platform/blob/782ef287ef3ae4767503a50c1085f823ec4707d4/README.md)
- [Mission Book](https://github.com/froekjaer/Mission-Platform/blob/782ef287ef3ae4767503a50c1085f823ec4707d4/docs/book/mission-book.md)
- [Trust, Edge and Device Adapter Model](https://github.com/froekjaer/Mission-Platform/blob/782ef287ef3ae4767503a50c1085f823ec4707d4/docs/architecture/trust-edge-device-model.md)
- [Mission Reference Model](https://github.com/froekjaer/Mission-Platform/blob/782ef287ef3ae4767503a50c1085f823ec4707d4/docs/architecture/mission-reference-model.md)
- [Mission Meta Model](https://github.com/froekjaer/Mission-Platform/blob/782ef287ef3ae4767503a50c1085f823ec4707d4/docs/architecture/mission-meta-model.md)
- [Architecture tests](https://github.com/froekjaer/Mission-Platform/blob/782ef287ef3ae4767503a50c1085f823ec4707d4/docs/architecture/architecture-tests.md)
- [Reality Principle](https://github.com/froekjaer/Mission-Platform/blob/782ef287ef3ae4767503a50c1085f823ec4707d4/docs/principles/reality-principle.md)
- [Capacity-adapted participation — research proposal](https://github.com/froekjaer/collaborative-intelligence/blob/84b51789a060007d86ed8443f7c02887cdde6632/research/CAPACITY_ADAPTED_PARTICIPATION_01.md)
- [Neuroinclusion and youth capabilities — research proposal](https://github.com/froekjaer/collaborative-intelligence/blob/84b51789a060007d86ed8443f7c02887cdde6632/research/NEUROINCLUSION_YOUTH_CAPABILITIES_01.md)
- [VIVE: Handicap og beskæftigelse 2025 (1. december 2026)](https://www.vive.dk/da/udgivelser/handicap-og-beskaeftigelse-2025-qz552dnz/)
- [Borger.dk: Hvem kan få fleksjob?](https://www.borger.dk/arbejde-dagpenge-ferie/Fleksjob-loentilskud-for-foertidspensionister-revalidering/hvem-kan-faa-fleksjob)
- [Borger.dk: Sygedagpenge, hvis du er lønmodtager](https://www.borger.dk/arbejde-dagpenge-ferie/Dagpenge-kontanthjaelp-og-sygedagpenge/sygedagpenge/sygedagpenge-hvis-du-er-loenmodtager)
- [STAR: Handicapkompenserende ordninger](https://star.dk/da/indsatser/handicapomraadet/handicapkompenserende-ordninger)
- [Børne- og Undervisningsministeriet: Introduktion til AMU og individuel kompetencevurdering](https://uvm.dk/uddannelse-til-voksne/arbejdsmarkedsuddannelser/hvad-og-hvor/introduktion-til-amu/)

- [VIVE: Handicap og beskæftigelse 2025, rapport tabel 3.1](https://www.vive.dk/media/pure/qz552dnz/32142939#page=36)
- [Christensen m.fl. 2019: dansk randomiseret IPS-studie](https://doi.org/10.1001/jamapsychiatry.2019.2291)
- [Rettelse til IPS-studiet, 2019](https://doi.org/10.1001/jamapsychiatry.2019.3294)
- [STAR: IPS-metoden](https://www.star.dk/indsatser/ips/ips-metoden)
- [Arbejdstilsynet: balance i arbejdsmængde og tid](https://at.dk/faa-viden/forebyg-stress/naar-du-har-travlt-paa-arbejde/)
- [Datatilsynet: forhold dig til AI-værktøjer](https://www.datatilsynet.dk/regler-og-vejledning/behandlingssikkerhed/ugens-sikkerhedstip/2024/mar/forhold-dig-til-ai-vaerktoejer)
