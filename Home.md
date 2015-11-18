# API

## `/_api/hotspots/{region}.json`

Returns all the hotspots in a region / city. Only working param right now is `hamburg`.

Example request http://refugeemaps.eu/_api/hotspots/hamburg.json returns:

```json
[{
  "category": "religion",
  "name": "Islamisches Zentrum Hamburg",
  "address": "SchÃ¶ne Aussicht 36, 22085 Hamburg, Germany",
  "position": {
    "lat": 53.57463,
    "lng": 10.00882
  },
  "translations": [{
    "language": "english",
    "text": ""
  }, {
    "language": "arabic",
    "text": ""
  }, {
    "language": "albanian",
    "text": ""
  }, {
    "language": "persian",
    "text": ""
  }, {
    "language": "german",
    "text": ""
  }]
}, {
  "category": "religion",
  "name": "Yeni Camii",
  "address": "Bei der Schilleroper 1, 22767 Hamburg, Germany",
  "position": {
    "lat": 53.55813,
    "lng": 9.96277
  },
  "translations": [{
    "language": "english",
    "text": "Mosque inside the Rindermarkthalle, on first floor"
  }, {
    "language": "arabic",
    "text": "Ù…Ø³Ø¬Ø¯ Ø¯Ø§Ø®Ù„ RindermarkthalleØŒ ÙÙŠ Ø§Ù„Ø·Ø§Ø¨Ù‚ Ø§Ù„Ø£ÙˆÙ„"
  }, {
    "language": "german",
    "text": "Moschee in der Rindermarkthalle, im ersten Stock"
  }, {
    "language": "persian",
    "text": "Ù…Ø³Ø¬Ø¯ Ø¯Ø§Ø®Ù„ RindermarkthalleØŒ Ø¯Ø± Ø·Ø¨Ù‚Ù‡ Ø§ÙˆÙ„"
  }, {
    "language": "albanian",
    "text": "Xhamia brenda Rindermarkthalle, nÃ« katin e parÃ«"
  }]
},
…
]
```