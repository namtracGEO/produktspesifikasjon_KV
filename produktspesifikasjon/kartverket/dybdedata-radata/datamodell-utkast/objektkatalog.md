### Datamodell

**Kilde:** [JSON Schema](inputs/dybdedata-radata/datamodell-utkast.feature_types.json)





<a href="datamodell-utkast_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-utkast_feature_catalogue.png" alt="Datamodell Datamodell (utkast)" style="max-width: 100%; height: auto;" /></a>

#### Fellesegenskaper (abstrakt)

abstrakt objekttype som bærer sentrale egenskaper som er anbefalt for bruk i produktspesifikasjoner. Merknad: Disse egenskapene skal derfor ikke modelleres inn i fagområdemodeller.

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt Merknad FKB: Unik identifikasjon av et objekt, ivaretas av den ansvarlige produsent/forvalter, og som kan benyttes av eksterne applikasjoner som referanse til objektet. Den unike identifikatoren er unik for kartobjektet og skal ikke endres i kartobjektets levetid. Dette må ikke forveksles med en tematisk identifikator (for eksempel bygningsnummer) som unikt identifiserer et objekt i virkeligheten. En bygning med samme bygningsnummer vil kunne representeres i mange kartprodukter der det finnes en unik identifikasjon i hver av dem. For FKB benyttes UUID (Universally unique identifier) som lokalId. Dette innebærer at lokalId alene alltid vil være unik. Likevel skal alltid navnerom også angis. Navnerom angir FKB-datasettet.</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator av et objekt Merknad: Det er dataleverendørens ansvar å sørge for at den lokale identifikatoren er unik innenfor navnerommet. For FKB-data benyttes UUID som lokalId.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til et objekt, anbefales å være en http-URI Eksempel: <a href="http://data.geonorge.no/SentraltStedsnavnsregister/1.0">http://data.geonorge.no/SentraltStedsnavnsregister/1.0</a> Merknad : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og må være registrert i data.geonorge.no eller data.norge.no</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans)</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>dato når objektet siste gang ble registrert/observert/målt i terrenget Merknad: I mange tilfeller er denne forskjellig fra Oppdateringsdato, da registrerte endringer kan bufres i en kortere eller lengre periode før disse legges inn i databasen. Ved førstegangsregistrering settes Datafangstdato lik førsteDatafangstdato.</td>
      <td>Date</td>
      <td>1</td>
    </tr>
    <tr>
      <td>gyldig<wbr />Fra</td>
      <td>dato for når objektet er gyldig fra</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>gyldig<wbr />Til</td>
      <td>dato for når objektet ikke lenger er gyldig</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### Sjømåling

Område som er dybdemålt i én oppmåling (survey), med opplysninger om når, hvordan og av hvem målingen er gjort. Samme objekttype som i Dybdedata – dekning. Tjenesten hadde 6 237 sjømålinger 18.12.2026, fra 1900 til 2026.<br /><br />UTKAST: laget fra OGC API-tjenesten. Definisjonene må kontrolleres av fagperson.

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>område</td>
      <td>Området som er målt. Tjenesten leverer Polygon (4 497) og MultiPolygon (1 740).</td>
      <td>GM_<wbr />Multi<wbr />Surface</td>
      <td>1</td>
    </tr>
    <tr>
      <td>sjømåling<wbr />Id</td>
      <td>Unik identifikator for oppmålingen (UUID). Brukes for å koble dekning og rådata.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>dataeier</td>
      <td>Virksomheten som eier dataene, for eksempel Kartverket, Kystverket, en havn eller en kommune. 150 ulike eiere i tjenesten.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>finansiør</td>
      <td>Hvem som har betalt for målingen. Tjenesten bruker i dag bare verdien «Mareano» (856 sjømålinger); tom ellers.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>år</td>
      <td>Året målingen ble gjort.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>startdato</td>
      <td>Første dag med måling.</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>sluttdato</td>
      <td>Siste dag med måling.</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>målemetode</td>
      <td>Hvordan dybden er målt.</td>
      <td><a href="#kodeliste-målemetode">Målemetode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dybdemåler</td>
      <td>Instrumentet som er brukt, for eksempel ekkolodd av typen EM 2040 eller håndlodd. 43 ulike verdier i tjenesten.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>logget<wbr />Bakspredning</td>
      <td>Om styrken på lydekkoet fra bunnen (bakspredning, backscatter) er lagret. Bakspredning sier noe om bunntypen.</td>
      <td>Boolean</td>
      <td>1</td>
    </tr>
    <tr>
      <td>logget<wbr />Vannsøyle</td>
      <td>Om ekkoet fra hele vannsøylen er lagret, ikke bare fra bunnen.</td>
      <td>Boolean</td>
      <td>1</td>
    </tr>
    <tr>
      <td>modellert</td>
      <td>Om det er laget en terrengmodell (rutenett) av målingen.</td>
      <td>Boolean</td>
      <td>1</td>
    </tr>
    <tr>
      <td>oppløsning</td>
      <td>Rutestørrelse i meter for terrengmodellen av målingen (0,25–50 m). Tom når det ikke er laget modell.</td>
      <td>Real<br />(enhet: m)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>måloppløsning</td>
      <td>Oppløsningen målingen var planlagt for (target_resolution). Enhet må bekreftes. Må bekreftes av fagperson.</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitetskrav</td>
      <td>Hvilket kvalitetskrav målingen er gjort etter.</td>
      <td><a href="#kodeliste-kvalitetskrav">Kvalitetskrav</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datakvalitet</td>
      <td>Datakvalitetskategori for sjømålingen, fra 1 (best) til 4 (dårligst).</td>
      <td><a href="#kodeliste-datakvalitetsklasse">Datakvalitetsklasse</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>totalt<wbr />Areal</td>
      <td>Målt areal. Enhet må bekreftes (verdiene spenner fra 0 til over 240 millioner). Må bekreftes av fagperson.</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>normalisert<wbr />Areal</td>
      <td>Areal omregnet til en felles standard. Hva normaliseringen går ut på, må forklares. Må bekreftes av fagperson.</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Fellesegenskaper</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt Merknad FKB: Unik identifikasjon av et objekt, ivaretas av den ansvarlige produsent/forvalter, og som kan benyttes av eksterne applikasjoner som referanse til objektet. Den unike identifikatoren er unik for kartobjektet og skal ikke endres i kartobjektets levetid. Dette må ikke forveksles med en tematisk identifikator (for eksempel bygningsnummer) som unikt identifiserer et objekt i virkeligheten. En bygning med samme bygningsnummer vil kunne representeres i mange kartprodukter der det finnes en unik identifikasjon i hver av dem. For FKB benyttes UUID (Universally unique identifier) som lokalId. Dette innebærer at lokalId alene alltid vil være unik. Likevel skal alltid navnerom også angis. Navnerom angir FKB-datasettet.</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator av et objekt Merknad: Det er dataleverendørens ansvar å sørge for at den lokale identifikatoren er unik innenfor navnerommet. For FKB-data benyttes UUID som lokalId.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til et objekt, anbefales å være en http-URI Eksempel: <a href="http://data.geonorge.no/SentraltStedsnavnsregister/1.0">http://data.geonorge.no/SentraltStedsnavnsregister/1.0</a> Merknad : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og må være registrert i data.geonorge.no eller data.norge.no</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans)</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>dato når objektet siste gang ble registrert/observert/målt i terrenget Merknad: I mange tilfeller er denne forskjellig fra Oppdateringsdato, da registrerte endringer kan bufres i en kortere eller lengre periode før disse legges inn i databasen. Ved førstegangsregistrering settes Datafangstdato lik førsteDatafangstdato.</td>
      <td>Date</td>
      <td>1</td>
    </tr>
    <tr>
      <td>gyldig<wbr />Fra</td>
      <td>dato for når objektet er gyldig fra</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>gyldig<wbr />Til</td>
      <td>dato for når objektet ikke lenger er gyldig</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
Fellesegenskaper

#### Dybdemåling

Ett målt dybdepunkt (x, y, z) fra en sjømåling. Leveres som ASCII x,y,z.<br /><br />UTKAST: forslag. Må kontrolleres av fagperson.

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>posisjon</td>
      <td>Punktets posisjon (x, y).</td>
      <td>GM_<wbr />Point</td>
      <td>1</td>
    </tr>
    <tr>
      <td>dybde</td>
      <td>Dybde i meter under vertikalt referansenivå (z).</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>sjømåling<wbr />Id</td>
      <td>Hvilken sjømåling punktet hører til.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>vertikal<wbr />Referanse</td>
      <td>Vertikalt referansenivå.</td>
      <td><a href="#kodeliste-vertikalreferanse">Vertikal<wbr />Referanse</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Fellesegenskaper</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt Merknad FKB: Unik identifikasjon av et objekt, ivaretas av den ansvarlige produsent/forvalter, og som kan benyttes av eksterne applikasjoner som referanse til objektet. Den unike identifikatoren er unik for kartobjektet og skal ikke endres i kartobjektets levetid. Dette må ikke forveksles med en tematisk identifikator (for eksempel bygningsnummer) som unikt identifiserer et objekt i virkeligheten. En bygning med samme bygningsnummer vil kunne representeres i mange kartprodukter der det finnes en unik identifikasjon i hver av dem. For FKB benyttes UUID (Universally unique identifier) som lokalId. Dette innebærer at lokalId alene alltid vil være unik. Likevel skal alltid navnerom også angis. Navnerom angir FKB-datasettet.</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator av et objekt Merknad: Det er dataleverendørens ansvar å sørge for at den lokale identifikatoren er unik innenfor navnerommet. For FKB-data benyttes UUID som lokalId.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til et objekt, anbefales å være en http-URI Eksempel: <a href="http://data.geonorge.no/SentraltStedsnavnsregister/1.0">http://data.geonorge.no/SentraltStedsnavnsregister/1.0</a> Merknad : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og må være registrert i data.geonorge.no eller data.norge.no</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans)</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>dato når objektet siste gang ble registrert/observert/målt i terrenget Merknad: I mange tilfeller er denne forskjellig fra Oppdateringsdato, da registrerte endringer kan bufres i en kortere eller lengre periode før disse legges inn i databasen. Ved førstegangsregistrering settes Datafangstdato lik førsteDatafangstdato.</td>
      <td>Date</td>
      <td>1</td>
    </tr>
    <tr>
      <td>gyldig<wbr />Fra</td>
      <td>dato for når objektet er gyldig fra</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>gyldig<wbr />Til</td>
      <td>dato for når objektet ikke lenger er gyldig</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
Fellesegenskaper

### Kodelister

#### <a id="kodeliste-målemetode"></a>«CodeList» Målemetode

**Definisjon:** Hvordan dybden er målt. Verdiene er de som finnes i tjenesten (feltet survey_method).

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>multistråle</td>
      <td>multibeam</td>
      <td></td>
    </tr>
    <tr>
      <td>enkeltstråleMedGrunnesøk</td>
      <td>single beam with shoals</td>
      <td></td>
    </tr>
    <tr>
      <td>enkeltstråle</td>
      <td>single beam</td>
      <td></td>
    </tr>
    <tr>
      <td>laser</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>loddesnor</td>
      <td>lead line</td>
      <td></td>
    </tr>
    <tr>
      <td>motorisertLoddesnor</td>
      <td>motorized lead line</td>
      <td></td>
    </tr>
    <tr>
      <td>annet</td>
      <td>other</td>
      <td></td>
    </tr>
    <tr>
      <td>udefinert</td>
      <td>undefined</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-kvalitetskrav"></a>«CodeList» Kvalitetskrav

**Definisjon:** Hvilket kvalitetskrav (standard og klasse) målingen er gjort etter. Verdiene er de som finnes i tjenesten (feltet quality_specification). S-44 er IHO sin standard for sjømåling; NHS er Kartverkets egne krav (Norwegian Hydrographic Service). Må bekreftes av fagperson.

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>s44Special</td>
      <td>S-44 special</td>
      <td></td>
    </tr>
    <tr>
      <td>s44Klasse1</td>
      <td>S-44 1</td>
      <td></td>
    </tr>
    <tr>
      <td>s44Klasse2</td>
      <td>S-44 2</td>
      <td></td>
    </tr>
    <tr>
      <td>s44Klasse3</td>
      <td>S-44 3</td>
      <td></td>
    </tr>
    <tr>
      <td>s44Klasse4</td>
      <td>S-44 4</td>
      <td></td>
    </tr>
    <tr>
      <td>s44Utg5Klasse1a</td>
      <td>S-44 5E 1a</td>
      <td></td>
    </tr>
    <tr>
      <td>s44Utg5Klasse1b</td>
      <td>S-44 5E 1b</td>
      <td></td>
    </tr>
    <tr>
      <td>s44Utg5Klasse2</td>
      <td>S-44 5E 2</td>
      <td></td>
    </tr>
    <tr>
      <td>nhsGenerell</td>
      <td>NHS general</td>
      <td></td>
    </tr>
    <tr>
      <td>nhsHavnOgLed</td>
      <td>NHS harbor and fairway</td>
      <td></td>
    </tr>
    <tr>
      <td>nhsKaiOgSpesial</td>
      <td>NHS quay and special</td>
      <td></td>
    </tr>
    <tr>
      <td>nhsDetaljert</td>
      <td>NHS detailed</td>
      <td></td>
    </tr>
    <tr>
      <td>nhsMareano</td>
      <td>NHS MAREANO</td>
      <td></td>
    </tr>
    <tr>
      <td>nhsMarineGrunnkart</td>
      <td>NHS Marine Basemaps</td>
      <td></td>
    </tr>
    <tr>
      <td>nhsMarineGrunnkartLidar</td>
      <td>NHS Marine Basemaps LIDAR</td>
      <td></td>
    </tr>
    <tr>
      <td>vitenskapeligBatymetri</td>
      <td>Scientific Bathymetry</td>
      <td></td>
    </tr>
    <tr>
      <td>crowdsourcet</td>
      <td>Crowdsourced Bathymetry</td>
      <td></td>
    </tr>
    <tr>
      <td>olex</td>
      <td>OLEX</td>
      <td></td>
    </tr>
    <tr>
      <td>detaljertIkkeNavigasjon</td>
      <td>Detailed non-navigation</td>
      <td></td>
    </tr>
    <tr>
      <td>ingenKvalitetskontroll</td>
      <td>No quality control</td>
      <td></td>
    </tr>
    <tr>
      <td>annet</td>
      <td>Other</td>
      <td></td>
    </tr>
    <tr>
      <td>manglerInformasjon</td>
      <td>Missing information</td>
      <td></td>
    </tr>
    <tr>
      <td>udefinert</td>
      <td>undefined</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-datakvalitetsklasse"></a>«CodeList» Datakvalitetsklasse

**Definisjon:** Datakvalitetskategorier fra 1 (best) til 4 (dårligst). Kilde: Kartverket, hjelpesiden for Dekningsgrad (styrhuset), 18.12.2026.

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>klasse1</td>
      <td>1</td>
      <td></td>
    </tr>
    <tr>
      <td>klasse2</td>
      <td>2</td>
      <td></td>
    </tr>
    <tr>
      <td>klasse3</td>
      <td>3</td>
      <td></td>
    </tr>
    <tr>
      <td>klasse4</td>
      <td>4</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-vertikalreferanse"></a>«CodeList» VertikalReferanse

**Definisjon:** Kodeliste (utkast) – fagperson må bekrefte verdiene.

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>sjøkartnull (LAT)</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>NN2000</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>
