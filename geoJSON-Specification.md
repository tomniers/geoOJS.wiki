
# geoJSON
- The geoJSON is of type FeatureCollection. If available, it contains features, administrativeUnits and temporal properties. 

## 1. features 
- A feature contains its type, its properties and its geometry 
- A feature is of type Feature
- The properties contains the provenance 
- The geometry contains a type and coordinates 

### 1.1 features - type 
- A feature is of type Feature

### 1.2 features - provenace 
- provenance for the feature is described by an id and a description, there are different possibilities as listed below 

<table>
  <thead>
    <tr>
      <th>id</th>
      <th>description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>11</td>
      <td>geometric shape created by user (drawing)</td>
    </tr>
    <tr>
      <td>12</td>
      <td>geometric shape created by user (edited the suggestion of the leaflet-control-geocoder by drawing)</td>
    </tr>
    <tr>
      <td>13</td>
      <td>geometric shape created by user (acceppting the suggestion of the leaflet-control-geocoder)</td>
    </tr>
  </tbody>
</table>

### 1.3 features - geometry 
- geometry for the feature is described by a type and coordinates 
- type can be Point, Polygon or LineString
- coordinates is an array of coordinate pairs

## 2. administrativeUnits 
- The administrative unit is stored for all features in the FeatureCollection. However, not for every single one. The administrative units that apply to all features are stored
- For an administrative unit, the name, geonameId, bbox, administrativeUnitSuborder, and provenance is stored 

### 2.1 administrativeUnits - name 
- is the aciiName got by the geonames.org, or an input string by the user 

### 2.1 administrativeUnits - geonameId 
- the geonameId is an unique Id given by geonames.org for each place 

### 2.1 administrativeUnits - bbox 
- bbox got by geonames.org 

### 2.1 administrativeUnits - administrativeUnitSuborder 
- For each administrative unit the hierarchy of the superior administrative units is stored in the form of asciiNames 

### 2.1 administrativeUnits - provenance 
- provenance for the administrative unit is described by an id and a description, there are different possibilities as listed below 

<table>
  <thead>
    <tr>
      <th>id</th>
      <th>description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>21</td>
      <td>administrative unit created by user (acceppting the suggestion of the geonames API, which was created on basis of a textual input)</td>
    </tr>
    <tr>
      <td>22</td>
      <td>administrative unit created by user (textual input, without suggestion of the geonames API)</td>
    </tr>
    <tr>
      <td>23</td>
      <td>administrative unit created by user (acceppting the suggestion of the geonames API , which was created on basis of a geometric shape input)</td>
    </tr>
  </tbody>
</table>

## 3. temporalProperties
- The temporalProperties descripe the temporal properties of the articles content 
- temporalProperties contains the unixDateRange and the provenance 

### 3.1 temporalProperties - unixDateRange
- is an array with to positions 
- each position contains a unix timestamp in milliseconds 
- the first position is the start, and the second the end 

### 3.1 temporalProperties - provenance 
- provenance for the administrative unit is described by an id and a description, there is one possibility as listed below 

<table>
  <thead>
    <tr>
      <th>id</th>
      <th>description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>31</td>
      <td>temporal properties created by user</td>
    </tr>
    </tr>
  </tbody>
</table>

If values are not available, it is signed with not available or it is completly not shown 


dfd
- 11: geometric shape created by user (drawing)
- 12: geometric shape created by user (edited the suggestion of the leaflet-control-geocoder by drawing)
- 13: geometric shape created by user (acceppting the suggestion of the leaflet-control-geocoder)
- 21: administrative unit created by user (acceppting the suggestion of the geonames API, which was created on basis of a textual input)
- 22: administrative unit created by user (textual input, without suggestion of the geonames API)
- 23: administrative unit created by user (acceppting the suggestion of the geonames API , which was created on basis of a geometric shape input)
- 31: temporal properties created by user

```{
    "type": "FeatureCollection",
    "features": [
        {
            "type": "Feature",
            "properties": {
                "provenance": {
                    "description": "geometric shape created by user (drawing)",
                    "id": 11
                }
            },
            "geometry": {
                "type": "Point",
                "coordinates": [
                    7.569408416748048,
                    51.964154032322156
                ]
            }
        }
    ],
    "administrativeUnits": [
        {
            "name": "Earth",
            "geonameId": 6295630,
            "bbox": "not available",
            "administrativeUnitSuborder": [
                "Earth"
            ],
            "provenance": {
                "description": "administrative unit created by user (acceppting the suggestion of the geonames API , which was created on basis of a geometric shape input)",
                "id": 23
            }
        },
        {
            "name": "Europe",
            "geonameId": 6255148,
            "bbox": {
                "east": 41.73303985595703,
                "south": 27.6377894797159,
                "north": 80.76416015625,
                "west": -24.532675386662543
            },
            "administrativeUnitSuborder": [
                "Earth",
                "Europe"
            ],
            "provenance": {
                "description": "administrative unit created by user (acceppting the suggestion of the geonames API , which was created on basis of a geometric shape input)",
                "id": 23
            }
        },
        {
            "name": "Federal Republic of Germany",
            "geonameId": 2921044,
            "bbox": {
                "east": 15.0418156516163,
                "south": 47.2701236047002,
                "north": 55.0583836008072,
                "west": 5.8663152683722
            },
            "administrativeUnitSuborder": [
                "Earth",
                "Europe",
                "Federal Republic of Germany"
            ],
            "provenance": {
                "description": "administrative unit created by user (acceppting the suggestion of the geonames API , which was created on basis of a geometric shape input)",
                "id": 23
            }
        },
        {
            "name": "Nordrhein-Westfalen",
            "geonameId": 2861876,
            "bbox": {
                "east": 9.46147836912997,
                "south": 50.3230119525423,
                "north": 52.5314434279375,
                "west": 5.86625035072566
            },
            "administrativeUnitSuborder": [
                "Earth",
                "Europe",
                "Federal Republic of Germany",
                "Nordrhein-Westfalen"
            ],
            "provenance": {
                "description": "administrative unit created by user (acceppting the suggestion of the geonames API , which was created on basis of a geometric shape input)",
                "id": 23
            }
        },
        {
            "name": "Regierungsbezirk Muenster",
            "geonameId": 2867539,
            "bbox": {
                "east": 8.320136134018338,
                "south": 51.48083809085128,
                "north": 52.47496744895713,
                "west": 6.386696630387
            },
            "administrativeUnitSuborder": [
                "Earth",
                "Europe",
                "Federal Republic of Germany",
                "Nordrhein-Westfalen",
                "Regierungsbezirk Muenster"
            ],
            "provenance": {
                "description": "administrative unit created by user (acceppting the suggestion of the geonames API , which was created on basis of a geometric shape input)",
                "id": 23
            }
        },
        {
            "name": "Kreisfreie Stadt Muenster",
            "geonameId": 3247442,
            "bbox": {
                "east": 7.774221787742527,
                "south": 51.840191151313945,
                "north": 52.0601755096113,
                "west": 7.473962942771039
            },
            "administrativeUnitSuborder": [
                "Earth",
                "Europe",
                "Federal Republic of Germany",
                "Nordrhein-Westfalen",
                "Regierungsbezirk Muenster",
                "Kreisfreie Stadt Muenster"
            ],
            "provenance": {
                "description": "administrative unit created by user (acceppting the suggestion of the geonames API , which was created on basis of a geometric shape input)",
                "id": 23
            }
        },
        {
            "name": "Muenster",
            "geonameId": 6553087,
            "bbox": {
                "east": 7.774221787742527,
                "south": 51.840191151313945,
                "north": 52.0601755096113,
                "west": 7.473962942771039
            },
            "administrativeUnitSuborder": [
                "Earth",
                "Europe",
                "Federal Republic of Germany",
                "Nordrhein-Westfalen",
                "Regierungsbezirk Muenster",
                "Kreisfreie Stadt Muenster",
                "Muenster"
            ],
            "provenance": {
                "description": "administrative unit created by user (acceppting the suggestion of the geonames API , which was created on basis of a geometric shape input)",
                "id": 23
            }
        },
        {
            "name": "Gievenbecker Reihe",
            "geonameId": 2920484,
            "bbox": {
                "east": 7.595547406691166,
                "south": 51.95347777399225,
                "north": 51.98109441197103,
                "west": 7.555972992188486
            },
            "administrativeUnitSuborder": [
                "Earth",
                "Europe",
                "Federal Republic of Germany",
                "Nordrhein-Westfalen",
                "Regierungsbezirk Muenster",
                "Kreisfreie Stadt Muenster",
                "Muenster",
                "Gievenbecker Reihe"
            ],
            "provenance": {
                "description": "administrative unit created by user (acceppting the suggestion of the geonames API , which was created on basis of a geometric shape input)",
                "id": 23
            }
        },
        {
            "name": "Gievenbeck",
            "geonameId": 8051527,
            "bbox": {
                "east": 7.595547406691166,
                "south": 51.95347777399225,
                "north": 51.98109441197103,
                "west": 7.555972992188486
            },
            "administrativeUnitSuborder": [
                "Earth",
                "Europe",
                "Federal Republic of Germany",
                "Nordrhein-Westfalen",
                "Regierungsbezirk Muenster",
                "Kreisfreie Stadt Muenster",
                "Muenster",
                "Gievenbecker Reihe",
                "Gievenbeck"
            ],
            "provenance": {
                "description": "administrative unit created by user (acceppting the suggestion of the geonames API , which was created on basis of a geometric shape input)",
                "id": 23
            }
        }
    ],
    "temporalProperties": {
        "unixDateRange": "[1600063695000,1603209224000]",
        "provenance": {
            "description": "temporal properties created by user",
            "id": 31
        }
    }
}
```