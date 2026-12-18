### Datamodell

**Kilde:** [OGC API - Features](https://hybasapi.atgcp1-prod.kartverket.cloud/collections?f=json)





<a href="datamodell-fra-ogc-api-features_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-fra-ogc-api-features_feature_catalogue.png" alt="Datamodell Datamodell fra OGC API - Features" style="max-width: 100%; height: auto;" /></a>

#### Survey coverages

Geographical areas delimiting surveys

Geometri:<br />Elementtype: feature<br />Type: geometry-any<br />Lagrings-CRS:<br />• <a href="http://www.opengis.net/def/crs/OGC/1.3/CRS84"><http://www.opengis.net/def/crs/OGC/1.3/CRS84></a><br />Koordinatreferansesystem (crs):<br />• <a href="http://www.opengis.net/def/crs/OGC/1.3/CRS84"><http://www.opengis.net/def/crs/OGC/1.3/CRS84></a><br />• <a href="http://www.opengis.net/def/crs/EPSG/0/4326"><http://www.opengis.net/def/crs/EPSG/0/4326></a><br />• <a href="http://www.opengis.net/def/crs/EPSG/0/4258"><http://www.opengis.net/def/crs/EPSG/0/4258></a><br />• <a href="http://www.opengis.net/def/crs/EPSG/0/25831"><http://www.opengis.net/def/crs/EPSG/0/25831></a><br />• <a href="http://www.opengis.net/def/crs/EPSG/0/25832"><http://www.opengis.net/def/crs/EPSG/0/25832></a><br />• <a href="http://www.opengis.net/def/crs/EPSG/0/25833"><http://www.opengis.net/def/crs/EPSG/0/25833></a><br />• <a href="http://www.opengis.net/def/crs/EPSG/0/25834"><http://www.opengis.net/def/crs/EPSG/0/25834></a><br />• <a href="http://www.opengis.net/def/crs/EPSG/0/25835"><http://www.opengis.net/def/crs/EPSG/0/25835></a><br />• <a href="http://www.opengis.net/def/crs/EPSG/0/25836"><http://www.opengis.net/def/crs/EPSG/0/25836></a><br />• <a href="http://www.opengis.net/def/crs/EPSG/0/3575"><http://www.opengis.net/def/crs/EPSG/0/3575></a>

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
      <td>geometry</td>
      <td>Elementtype: feature<br />OGC-rolle: primary-geometry</td>
      <td>geometry-any</td>
      <td></td>
    </tr>
    <tr>
      <td>survey_<wbr />id</td>
      <td>survey_id<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>data_<wbr />owner</td>
      <td>data_owner</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>year</td>
      <td>year</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>date_<wbr />start</td>
      <td>date_start</td>
      <td>date (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>date_<wbr />end</td>
      <td>date_end</td>
      <td>date (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>depth_<wbr />sensor</td>
      <td>depth_sensor</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>logged_<wbr />backscatter</td>
      <td>logged_backscatter</td>
      <td>boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>logged_<wbr />water_<wbr />column</td>
      <td>logged_water_column</td>
      <td>boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>survey_<wbr />method</td>
      <td>survey_method</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>total_<wbr />area</td>
      <td>total_area</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>normalised_<wbr />area</td>
      <td>normalised_area</td>
      <td>number</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>quality_<wbr />specification</td>
      <td>quality_specification</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>resolution</td>
      <td>resolution</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>modeled</td>
      <td>modeled</td>
      <td>boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>financier</td>
      <td>financier</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>data_<wbr />quality</td>
      <td>data_quality</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>target_<wbr />resolution</td>
      <td>target_resolution</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>
