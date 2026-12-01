# Talonrakennusalan ammattitutkinto

Näytön vastaanotto- ja arviointityökalu talonrakennusalan ammattitutkintoon. Käyttöliittymä ja arviointitoiminnot perustuvat Logistiikka-alan ammattitutkinnot -sovellukseen.

## Sisältö

- Toimitetun perusteen kaikki 67 nimettyä tutkinnon osaa ja 1809 ammattitaitovaatimusta.
- Pakollinen osa 45 osp sekä 66 valinnaista osaa jaettuna perusteen kymmeneen työtehtäväryhmään. Tutkinnon laajuus 150 osp, valinnaisten osuus 105 osp.
- Kunkin osan arviointiperuste ja ammattitaidon osoittamistavat, mukaan lukien työsuunnitelman sisältövaatimukset.
- Torninosturin kuljetuksessa näytetään perusteen edeltävä Varastonosturin kuljetus -vaatimus.

## Arviointi ja tallennus

Merkitse jokainen arviointikohta hyväksytyksi, hylätyksi tai jätä tyhjäksi. Hyväksyttyjen osuus lasketaan kaikista tutkinnon osan arviointikohdista. Tyhjät kohdat edellyttävät osakohtaista yhteistä kirjallista täydennystä; hylätyt kohdat tarvitsevat oman perustelun. Täydennys ei muuta kohtaa hyväksytyksi. Loppuarvion antaa arvioija erikseen. Tyhjä loppuarvio näkyy raportissa keskeneräisenä.

Tiedot tallentuvat tämän laitteen selaimeen automaattisesti. Arviointien tai täydennysten muuttaminen tyhjentää kyseisen osan loppuarvion ja allekirjoitukset. Näytön tietojen muuttaminen tyhjentää allekirjoitukset.

Sovelluksen linkin jakaminen jakaa vain osoitteen. Arviointitiedot tallennetaan tai jaetaan PDF-raporttina. Jos laite ei tue PDF:n jakamista, raportti ladataan ja sen voi jakaa laitteen tiedostoista.

Sovellus on asennettava PWA. Ensimmäisen verkkokäynnin ja tiedostojen latautumisen jälkeen se toimii ilman verkkoyhteyttä. Selaintietojen poistaminen poistaa myös paikalliset arviot. Tallenna PDF ennen näytön päättämistä.

## Aineisto ja rajaus

Käyttäjän toimittama Talonrakennusalan ammattitutkinto.pdf. Määräys OPH-7507-2025, voimaantulo 1.8.2026, PDF luotu 9.6.2026. Data sisältää PDF-lähdesivut arviointikohdille sekä osoittamistavoille. `data.js` säilyttää lähteen sanamuodot; ainoastaan rivinvaihdot ja PDF:n tavutusmerkit on normalisoitu. Perusteen nimiasu "Vaipparakenteen kosteuseritys" on säilytetty.

Muista tutkinnoista valittavien osien, korkeakouluopintojen ja paikallisten osien vaatimuksia ei määritellä tässä PDF:ssä, joten niitä ei ole luotu valmiiksi arviointikohteiksi. Työkalun ryhmittely ei estä osien yhdistämistä eri työtehtäväryhmistä. Työkalu ei päätä koko tutkinnon muodostumista tai pätevyyttä.

## Käynnistys ja julkaisu

Staattinen sovellus ilman rakennusvaihetta. Paikallinen käynnistys: `python3 -m http.server 8000` tässä kansiossa. GitHub Pages: Settings → Pages → Deploy from a branch → main / root.

PDF: jsPDF 2.5.1 (MIT-lisenssi kirjastotiedostossa), upotetut DejaVu Sans -fontit (FONT-LICENSE.txt).
