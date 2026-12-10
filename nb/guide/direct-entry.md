# Direktepåmelding

Time4o sin direktepåmelding kan brukes som eneste påmeldingsløsning, eller som et suplement til f.eks. Eventor sin påmeldingsløsning. Kortbetaling med Stripe er også tilgjengelig.

Fordelen med Time4o sin påmeldingsløsning i motsetning til Eventor, er at den holder styr på antall ledige kart og antall ledige starttider.
Når Eventor har stengt sin påmelding og startlister er trukket kan direktepåmeldingen åpne for å ta i mot påmeldinger fram til det er tomt for kart eller starttider uten at arrangør må følge med.

Den er tilpasset mobilskjerm og arrangør kan skrive ut og henge opp en QR kode som peker til direktepåmeldingen.

Det er også mulig å selv endre brikkenummer i direktepåmeldingsløsningen, enten basert på [tilsendt e-post](/nb/guide/tutorials/entry-email) eller via en påmeldingsliste.

## Åpne direktepåmelding

1. Gå til ***Arrangement*** > ***Løp***
2. Åpne aktuelt løp og gå til fanen ***Direktepåmelding***.
3. Huk av for ***Tillat direktepåmelding***

- Link til direktepåmeldingen ligger på dashbordet.
- QR-kode kan lastes ned som PDF via link nederst på direktepåmeldingssiden.

Dette er alt som trengs for å åpne direktepåmeldingen. Det finnes derimot flere konfigueringsmuligheter. 

## Kortbetaling Stripe {#stripe}

**Slik aktiverer du Stripe-betaling**

1. **Tilgang på klientnivå**
   Stripe-betaling må først være slått på for klienten din. Dersom du ikke ser Stripe-seksjonen under klientinnstillinger, ta kontakt med support for å få funksjonen aktivert.
2. **Koble til Stripe-konto**
   Gå til klientens **Innstillinger** og klikk på **«Koble til Stripe»**. Du blir sendt videre til Stripe for å opprette eller koble til klubbens Stripe-konto og fullføre registreringen.
   - Hvis du avbryter underveis, kan du når som helst fortsette via **«Fullfør Stripe-oppsett»**.
   - Når oppsettet er startet, lagres klientens **Stripe account ID** automatisk. Feltet er skrivebeskyttet – kontakt support dersom konto-ID må endres senere.
3. **Slå på betaling på det enkelte løpet**
   Gå til løpsinnstillingene under fanen **Direktepåmelding**, aktiver direktepåmelding og huk av for kortbetaling med Stripe.

**Regler og muligheter ved kortbetaling**

- **Kun ved beløp over 0 kr:** Kortbetaling kreves kun dersom totalbeløpet for påmeldingen er større enn 0.
- **Direkte utbetaling til arrangør:** Betalingene går direkte til arrangørens tilknyttede Stripe-konto (fratrukket gebyrer).
- **Salgs- og påmeldingsvilkår:** Ved direktepåmelding må deltakeren godta salgs- og påmeldingsvilkårene (der arrangørens opplysninger vises) samt bekrefte at personvernerklæringen er lest før påmeldingen kan fullføres.
- **Unntak for utvalgte organisasjoner (faktura i stedet for kort):**
  - På enkeltorganisasjoner i arrangementet kan du huke av for **«Deaktiver betaling»**. Innstillingen arves automatisk av alle underorganisasjoner slik at du kan velge "NOF" om du vil unnta alle norske klubber.
  - På løpet kan du deretter aktivere **«Deaktiver kortbetaling for merkede organisasjoner»** for å frita disse organisasjonene (og deres underorganisasjoner) fra påkrevd kortbetaling.
  - Ønsker du at deltakere fra disse organisasjonene likevel skal ha mulighet til å betale med kort, kan du i tillegg aktivere **«Gjør kortbetaling valgfritt for merkede organisasjoner»**.
  - 
**Kvittering/faktura** 
- Deltageren får tilsendt en e-postbekreftelse med lenke til faktura. Lenken til faktura vises også når påmeldingen er fullført.
  


## E-postbekreftelse

Ved påmelding må deltageren oppgi e-postadressen. En påmeldingsbekreftelse med en link vil bli sendt til denne e-postadressen.
På løpet finnes det et felt man kan legge inn egen info som vises i e-posten.

Det er også mulig å sende ut påmeldingsbekreftelse til alle deltagere via følgende [oppgave](/nb/tasks/send-entry-email).

## Endringer

Hvis det åpnet for å tillate endringer, kan deltagerne endre påmeldingen sin via linken de mottar i e-postbekreftelsen.

Hvis påmeldingslisten publiseres kan deltagerne også endre sin påmelding via denne. Dette vil være aktuelt for deltagere som er påmeldt på andre måter, f.eks. via Eventor, og dermed ikke nødvendigvis har fått tilsendt en påmeldingsbekreftelse.

Merk at alle med linken til påmeldingslisten kan endre påmeldingen til alle deltagere.

::: warning OBS!
Foreløpig er det kun brikkenummer som kan endres. Det vil komme mulighet for å gjøre flere endringer. 
:::


## Klasser

- Deltageren kan kun melde seg på i klasser som deltageren er kvalifisert for basert på kjønn og alder, samt har ledige plasser.
- På løpet kan man velge om direktepåmeldingen kun skal være tilgjengelig for klasser med f.eks. fristart.
- På klassenivå kan man unnta klasser fra å ikke ha direktepåmelding (***Klasser*** > ***Direktepåmelding***)

## Påmeldingsbegrensning

Det er flere måter å begrense antall påmeldte i en klasse via direktepåmeldingen. Innstillingen ***Påmeldingsbegrensning*** kan settes på løpet og overstyres per klasse.

Når begrensningen er nådd vil det ikke være mulig å melde seg på i klassen.

| Påmeldingsbegrensning | Beskrivelse |
| :--- | :--- |
| **Ingen begrensning** | Klassen tar i mot ubegrenset antall påmeldinger. |
| **Ledige starter** | Klassen kan ta i mot påmeldinger så lenge det er ledige [starter](/nb/resources/event/starts). |
| **Ledige kart** | Klassen kan ta i mot påmeldinger så lenge det er ledige kart. Antall ledige kart oppgis på [løypene](/nb/resources/event/courses_controls). |
| **Maks antall påmeldinger (klasse)** | Antall påmeldinger totalt sett kan angis på klassen. Direktepåmeldingen stenges for klassen når maks antall påmeldinger er nådd. |
| **Kombinasjon** | Dette er den anbefalte metoden i de fleste sammenhenger. Når denne er valgt er det laveste verdi av antall ledige starter, ledige kart og maks antall påmeldinger som benyttes. Den hensyntar kun de alternativene som har satt en verdi. Dvs. om klassen ikke har noen starter, og det ikke er satt maks antall på klassen, så er det antall ledige kart som benyttes. Hvis heller ikke antall kart er satt, dvs. ingen verdier er satt, så tar klassen i mot ubegrenset antall påmeldinger. |


## Starttildeling

Direktepåmeldingen kan automatisk tildele ledige starter til påmeldte, eller den påmeldte kan selv velge starttid.

Innstillingen ***Starttildeling*** kan settes på løpet og overstyres per klasse.












