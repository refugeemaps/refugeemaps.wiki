# API

## `/_api/hotspots/{location}.json`

Returns all the hotspots in a location / city. Only working param right now is `hamburg`.

Example request http://refugeemaps.eu/_api/hotspots/hamburg.json returns something like this:

```json
[{
  "category": "religion",
  "name": "Yeni Camii",
  "openingHours": "Opens in the morning and closes in the evening",
  "address": "Bei der Schilleroper 1, 22767 Hamburg, Germany",
  "position": {
    "lat": 53.55813,
    "lng": 9.96277
  },
  "translations": [
    {"language": "english", "text": "Mosque inside the Rindermarkthalle, on first floor"},
    {"language": "albanian", "text": "Xhamia brenda Rindermarkthalle, në katin e parë"},
    {"language": "german", "text": "Moschee in der Rindermarkthalle, im ersten Stock"},
    {"language": "persian", "text": "مسجد داخل Rindermarkthalle، در طبقه اول"},
    {"language": "arabic", "text": "مسجد داخل Rindermarkthalle، في الطابق الأول"}
  ]
},
…
]
```