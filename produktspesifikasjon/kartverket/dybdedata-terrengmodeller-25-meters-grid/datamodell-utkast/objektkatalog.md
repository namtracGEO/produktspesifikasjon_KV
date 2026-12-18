### Datamodell

**Kilde:** [JSON Schema](inputs/dybdedata-terrengmodeller-25-meters-grid/datamodell-utkast.feature_types.json)





<a href="datamodell-utkast_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-utkast_feature_catalogue.png" alt="Datamodell Datamodell (utkast)" style="max-width: 100%; height: auto;" /></a>

#### Dybdemodell

Terrengmodell for havbunnen med 25 meters rutenett. Datasettet er et rutenett (raster). Hver rute har én verdi.<br /><br />UTKAST: forslag laget fra metadata. Må kontrolleres av fagperson.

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
      <td>rutenett</td>
      <td>Rutenettet med cellestørrelse og utstrekning. Cellestørrelse må fylles inn.</td>
      <td>Rutenett</td>
      <td>1</td>
    </tr>
    <tr>
      <td>dybde</td>
      <td>Dybde i meter under vertikalt referansenivå (må oppgis, for eksempel sjøkartnull/LAT). Cellestørrelse 25 m.</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>vertikal<wbr />Referanse</td>
      <td>Vertikalt referansenivå.</td>
      <td><a href="#kodeliste-characterstring">Character<wbr />String</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>modellversjon</td>
      <td>Modellkjøring eller versjon.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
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
