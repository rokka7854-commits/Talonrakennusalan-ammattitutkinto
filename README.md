# Rakennus- ja kiinteistöalan AT ja EAT

Näytön vastaanotto- ja arviointityökalu yhdeksään käyttäjän toimittamaan tutkinnon perusteeseen. Mukana on 351 nimettyä tutkinnon osaa ja 10 386 arviointikohtaa. Päivitetty 3.12.2026.

## Tutkinnot ja lähteet

| Tutkinto | Osia | Määräys | Voimaantulo |
| --- | ---: | --- | --- |
| Talonrakennusalan ammattitutkinto | 67 | OPH-7507-2025 | 1.8.2026 |
| Maarakennusalan ammattitutkinto | 65 | OPH-3790-2025 | 01.01.2026 |
| Puhtaus- ja kiinteistöpalvelualan ammattitutkinto | 38 | OPH-1172-2025 | 01.08.2025 |
| Taideteollisuusalan ammattitutkinto | 59 | OPH-3917-2025 | 01.01.2026 |
| Talonrakennusalan erikoisammattitutkinto | 9 | OPH-3829-2025 | 01.01.2026 |
| Maarakennusalan erikoisammattitutkinto | 13 | OPH-3826-2025 | 01.01.2026 |
| Puhtaus- ja kiinteistöpalvelualan erikoisammattitutkinto | 11 | OPH-1173-2025 | 01.08.2025 |
| Rakennusalan työmaajohdon erikoisammattitutkinto | 22 | OPH-7073-2024 | 01.06.2025 |
| Taideteollisuusalan erikoisammattitutkinto | 67 | OPH-2268-2022 | 01.10.2022 |

Lähteet ovat samannimiset käyttäjän toimittamat PDF-tiedostot. Sovellus käyttää niiden ammattitaitovaatimuksia, tarkkoja hyväksytyn suorituksen kriteerejä sekä ammattitaidon / osaamisen osoittamisen tekstejä. Vanhan talonrakennusalan AT:n kaikki tekstit ja tunnisteet on säilytetty. Uusien tutkintojen yksikkötunnisteissa on tutkintokohtainen etuliite, jotta yhteisillä koodeilla esiintyvät osat ja niiden arviot eivät sekoitu.

## Käyttö

1. Kirjaa näytön tiedot ja valitse tutkinto. Tarvittaessa valitse osaamisala tai tutkintonimike. Mukana on 54 perusteen mukaista valintakokonaisuutta; tutkintonimikkeet eivät tarkoita erillisiä osaamisaloja.
2. Avaa ryhmät, etsi osia nimellä tai koodilla ja valitse tämän näytön osat. Pakolliset ja valinnaiset ryhmät seuraavat lähteen rakennetta. Muiden saman tutkinnon osien soveltuvuus tarkistetaan tutkinnon perusteista. Samaa osaa ei näytetä kahteen kertaan, vaikka se esiintyisi perusteen useissa ryhmissä.
3. Arvioi kohdat hyväksytty/hylätty/tyhjä. Prosenttiosuus lasketaan kaikista osan kohdista. Tarkat arviointitaulukon kriteerit ovat arvioitavia kohtia; niitä edeltävä yleinen vaatimusluettelo avautuu erikseen.
4. Kirjaa tyhjistä kohdista osakohtainen yhteinen täydennys ja hylkäyksistä omat perustelut. Anna erillinen loppuarvio, vahvista opiskelijan tiedonsaanti arvioinnin tarkistamisesta ja oikaisusta sekä allekirjoita.
5. Tallenna tai jaa PDF. Sovelluksen linkin jakaminen välittää vain osoitteen. PDF luodaan laitteella ja sisältää valitun tutkinnon sekä valintakokonaisuuden tiedot, arvioinnit, osoittamistavat, täydennykset ja vahvistuksen.

Tutkinto- tai osaamisalavalinnan vaihtaminen tyhjentää valittujen osien listan ja allekirjoitusvahvistukset; kirjatut arviointikohdat säilyvät laitteella. Arvioiden, täydennysten, loppuarvioiden tai näytön tietojen muuttaminen edellyttää allekirjoitusten ja tiedoksiannon vahvistamista uudelleen. Tyhjät loppuarviot näkyvät raportissa keskeneräisinä. Hylätty arviointikohta estää hyväksytyn loppuarvion.

## Rajaukset

Osissa, joissa peruste viittaa osaamisen osoittamiseen toisella tutkinnolla tai asiakirjoilla, lähteen teksti näytetään sellaisenaan. Siihen ei ole keksitty uusia yksityiskohtaisia kriteerejä. Kuljetusalan perustason ammattipätevyyden erilliset suorittamis- ja arviointiohjeet ovat mukana lähteen mukaan.

Muista tutkinnoista tuotavien osien, paikallisten osien ja korkeakouluopintojen vaatimuksia ei ole luotu ilman kyseistä lähdettä. Työkalu ei päätä koko tutkinnon muodostumista tai pätevyyttä. Se sisältää toimitetut perusteet niiden ilmoitetuilla voimaantuloajoilla.

PDF-teksteistä on normalisoitu rivinvaihdot ja PDF:n tavutusmerkit. Raportin typografiassa luettelomerkit esitetään yhdysmerkeillä ja kreikkalainen puolipiste tavallisena puolipisteenä.

## Tallennus ja asennus

Tiedot tallentuvat selaimen localStorageen samalla alkuperäisellä avaimella `talonrakennusalan-ammattitutkinto-v1`. Osoite ja PWA:n `id`, `scope` ja `start_url` säilyvät, joten vanhat talonrakennusalan AT:n arviot toimivat päivityksen jälkeen. Eri tutkintojen välillä käytetään samaa näytön perustietolomaketta. Työkalu toimii ilman kirjautumista ja arviointitietojen palvelintallennusta.

PWA toimii ensimmäisen kokonaisen verkkolatauksen jälkeen ilman yhteyttä. Avaa sovellus verkossa päivityksen lataamiseksi. Selaintietojen poistaminen poistaa paikalliset arviot; tallenna valmis PDF ennen tietojen tyhjennystä.

## Julkaisu

Staattinen sovellus ilman rakennusvaihetta. GitHub Pages: `main` / root. Alkuperäinen repository ja sovellusosoite on säilytetty; sovelluksen nimi, manifesti ja kuvakkeet ovat uudet.

PDF: jsPDF 2.5.1 (MIT-lisenssi kirjastotiedostossa), upotetut DejaVu Sans -fontit (FONT-LICENSE.txt).
