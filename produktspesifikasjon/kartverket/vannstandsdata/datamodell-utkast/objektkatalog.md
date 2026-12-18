### Datamodell

**Kilde:** [JSON Schema](inputs/vannstandsdata/datamodell-utkast.feature_types.json)





<a href="datamodell-utkast_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-utkast_feature_catalogue.png" alt="Datamodell Datamodell (utkast)" style="max-width: 100%; height: auto;" /></a>

#### Vannstandsstasjon

Fast målestasjon for vannstand langs kysten.<br /><br />UTKAST: forslag laget fra tjenesten og metadata. Må kontrolleres av fagperson.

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
      <td>Stasjonens posisjon.</td>
      <td>Punkt</td>
      <td>1</td>
    </tr>
    <tr>
      <td>stasjonskode</td>
      <td>Kortkode for stasjonen.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>stasjonsnavn</td>
      <td>Navn på stasjonen.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>idriftsatt</td>
      <td>Dato stasjonen ble satt i drift.</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### Vannstandsverdi

Én verdi i en tidsserie for et sted (målt, beregnet, varslet eller predikert).<br /><br />UTKAST: forslag laget fra tjenesten og metadata. Må kontrolleres av fagperson.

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
      <td>Stedet verdien gjelder (stasjon eller modellert sted).</td>
      <td>Punkt</td>
      <td>1</td>
    </tr>
    <tr>
      <td>tidspunkt</td>
      <td>Tidspunkt i UTC.</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>vannstand</td>
      <td>Vannstand i centimeter over referansenivået.</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>datatype</td>
      <td>Hva slags verdi det er.</td>
      <td><a href="#kodeliste-characterstring">Character<wbr />String</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>referansenivå</td>
      <td>Høydereferansen verdien er oppgitt mot.</td>
      <td><a href="#kodeliste-characterstring">Character<wbr />String</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

### Kodelister

#### <a id="kodeliste-characterstring"></a>«CodeList» CharacterString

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
      <td>observasjon</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>tidevannsprediksjon</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>vannstandsvarsel</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>værvirkning</td>
      <td></td>
      <td></td>
    </tr>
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
    <tr>
      <td>middelvann</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>laveste astronomiske tidevann</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>høyeste astronomiske tidevann</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>
