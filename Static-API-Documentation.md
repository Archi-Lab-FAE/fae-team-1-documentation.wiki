Stand: [19.01.2020](https://github.com/Archi-Lab-FAE/fae-team-1-service/commit/fe54a7d919b05e54e3b554320741e829ce0c5ca1)

<h1 id="openapi-definition-demenziell-erkrankter-controller">demenziell-erkrankter-controller</h1>

## getKontaktpersonById

<a id="opIdgetKontaktpersonById"></a>

`GET /demenziell-erkrankte/{demenziellErkrankterId}/kontaktpersonen/{kontaktPersonId}`

*Kontaktperson mit ID eines Demenziell Erkrankten ausgeben*

<h3 id="getkontaktpersonbyid-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|demenziellErkrankterId|path|string|true|ID des Demenziell Erkrankten|
|kontaktPersonId|path|string|true|ID der Kontaktperson|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "name": "string",
  "vorname": "string",
  "telefonnummer": "string",
  "aktiv": true
}
```

> 404 Response

<h3 id="getkontaktpersonbyid-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Kontaktpersonen mit gegebener ID eines Demenziell Erkrankten wird ausgegeben|[Kontaktperson](#schemakontaktperson)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Demenziell Erkrankter mit gegebener ID existiert nicht oder Kontaktperson mit gegebener ID existiert für Demenziell Erkrankten nicht|string|

<aside class="success">
This operation does not require authentication
</aside>

## updateKontaktpersonForDemenziellErkrankten

<a id="opIdupdateKontaktpersonForDemenziellErkrankten"></a>

`PUT /demenziell-erkrankte/{demenziellErkrankterId}/kontaktpersonen/{kontaktPersonId}`

*Kontaktpersonen für Demenziell Erkrankten aktualisieren*

> Body parameter

<h3 id="updatekontaktpersonfordemenziellerkrankten-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|kontaktperson|undefined|any|true|Kontaktperson des Demenziell Erkrankten|
|demenziellErkrankterId|path|string|true|ID des Demenziell Erkrankten|
|kontaktPersonId|path|string|true|ID der Kontaktperson|
|body|body|[KontaktpersonDTO](#schemakontaktpersondto)|false|none|
|» id|body|string|false|none|
|» name|body|string|false|none|
|» vorname|body|string|false|none|
|» telefonnummer|body|string|false|none|
|» aktiv|body|boolean|false|none|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "name": "string",
  "vorname": "string",
  "telefonnummer": "string",
  "aktiv": true
}
```

> 404 Response

<h3 id="updatekontaktpersonfordemenziellerkrankten-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Kontaktperson wird aktualisiert und ausgegeben|[Kontaktperson](#schemakontaktperson)|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Kontaktperson wird angelegt und ausgegeben|[Kontaktperson](#schemakontaktperson)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Demenziell Erkrankter mit gegebener ID existiert nicht|string|

<aside class="success">
This operation does not require authentication
</aside>

## deleteKontaktpersonForDemenziellErkrankten

<a id="opIddeleteKontaktpersonForDemenziellErkrankten"></a>

`DELETE /demenziell-erkrankte/{demenziellErkrankterId}/kontaktpersonen/{kontaktPersonId}`

*Kontaktpersonen für Demenziell Erkrankten löschen*

<h3 id="deletekontaktpersonfordemenziellerkrankten-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|demenziellErkrankterId|path|string|true|ID des Demenziell Erkrankten|
|kontaktPersonId|path|string|true|ID der Kontaktperson|

> Example responses

> 404 Response

<h3 id="deletekontaktpersonfordemenziellerkrankten-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|Kontaktperson wird gelöscht|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Demenziell Erkrankter mit gegebener ID existiert nicht|string|

<aside class="success">
This operation does not require authentication
</aside>

## getPositionssenderById

<a id="opIdgetPositionssenderById"></a>

`GET /demenziell-erkrankte/{demenziellErkrankterId}/positionssender/{positionssenderId}`

*Positionssender mit ID eines Demenziell Erkrankten ausgeben*

<h3 id="getpositionssenderbyid-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|demenziellErkrankterId|path|string|true|ID des Demenziell Erkrankten|
|positionssenderId|path|string|true|ID des Positionssenders|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "letzteWartung": "2020-01-19T18:25:24Z"
}
```

> 404 Response

<h3 id="getpositionssenderbyid-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Positionssender mit gegebener ID eines Demenziell Erkrankten wird ausgegeben|[Positionssender](#schemapositionssender)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Demenziell Erkrankter mit gegebener ID existiert nicht oder Positionssender mit gegebener ID existiert für Demenziell Erkrankten nicht|string|

<aside class="success">
This operation does not require authentication
</aside>

## updatePositionssenderForDemenziellErkrankten

<a id="opIdupdatePositionssenderForDemenziellErkrankten"></a>

`PUT /demenziell-erkrankte/{demenziellErkrankterId}/positionssender/{positionssenderId}`

*Positionssender für Demenziell Erkrankten aktualisieren*

> Body parameter

<h3 id="updatepositionssenderfordemenziellerkrankten-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|positionssender|undefined|any|true|Positionssender des Demenziell Erkrankten|
|demenziellErkrankterId|path|string|true|ID des Demenziell Erkrankten|
|positionssenderId|path|string|true|ID des Positionssenders|
|body|body|[PositionssenderDTO](#schemapositionssenderdto)|false|none|
|» id|body|string|false|none|
|» letzteWartung|body|string(date-time)|false|none|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "letzteWartung": "2020-01-19T18:25:24Z"
}
```

> 404 Response

<h3 id="updatepositionssenderfordemenziellerkrankten-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Positionssender wird aktualisiert und ausgegeben|[Positionssender](#schemapositionssender)|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Positionssender wird angelegt und ausgegeben|[Positionssender](#schemapositionssender)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Demenziell Erkrankter mit gegebener ID existiert nicht|string|

<aside class="success">
This operation does not require authentication
</aside>

## deletePositionssenderForDemenziellErkrankten

<a id="opIddeletePositionssenderForDemenziellErkrankten"></a>

`DELETE /demenziell-erkrankte/{demenziellErkrankterId}/positionssender/{positionssenderId}`

*Positionssender für Demenziell Erkrankten löschen*

<h3 id="deletepositionssenderfordemenziellerkrankten-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|demenziellErkrankterId|path|string|true|ID des Demenziell Erkrankten|
|positionssenderId|path|string|true|ID des Positionssenders|

> Example responses

> 404 Response

<h3 id="deletepositionssenderfordemenziellerkrankten-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|Positionssender wird gelöscht|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Demenziell Erkrankter mit gegebener ID existiert nicht|string|

<aside class="success">
This operation does not require authentication
</aside>

## getAllPositionssenderForDemenziellErkrankten

<a id="opIdgetAllPositionssenderForDemenziellErkrankten"></a>

`GET /demenziell-erkrankte/{demenziellErkrankterId}/positionssender`

*Alle Positionssender eines Demenziell Erkrankten ausgeben*

<h3 id="getallpositionssenderfordemenziellerkrankten-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|demenziellErkrankterId|path|string|true|ID des Demenziell Erkrankten|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "letzteWartung": "2020-01-19T18:25:24Z"
  }
]
```

> 404 Response

<h3 id="getallpositionssenderfordemenziellerkrankten-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Liste aller Positionssender eines Demenziell Erkrankten wird ausgegeben|Inline|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Demenziell Erkrankter mit gegebener ID existiert nicht|string|

<h3 id="getallpositionssenderfordemenziellerkrankten-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[Positionssender](#schemapositionssender)]|false|none|none|
|» id|string|false|none|none|
|» letzteWartung|string(date-time)|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## createPositionssenderForDemenziellErkrankten

<a id="opIdcreatePositionssenderForDemenziellErkrankten"></a>

`POST /demenziell-erkrankte/{demenziellErkrankterId}/positionssender`

*Positionssender für Demenziell Erkrankten anlegen*

> Body parameter

<h3 id="createpositionssenderfordemenziellerkrankten-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|positionssender|undefined|any|true|Positionssender des Demenziell Erkrankten|
|demenziellErkrankterId|path|string|true|ID des Demenziell Erkrankten|
|body|body|[PositionssenderDTO](#schemapositionssenderdto)|false|none|
|» id|body|string|false|none|
|» letzteWartung|body|string(date-time)|false|none|

> Example responses

> 201 Response

```json
{
  "id": "string",
  "letzteWartung": "2020-01-19T18:25:24Z"
}
```

> 404 Response

<h3 id="createpositionssenderfordemenziellerkrankten-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Positionssender wird angelegt und ausgegeben|[Positionssender](#schemapositionssender)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Demenziell Erkrankter mit gegebener ID existiert nicht|string|

<aside class="success">
This operation does not require authentication
</aside>

## getAllKontaktpersonenForDemenziellErkrankten

<a id="opIdgetAllKontaktpersonenForDemenziellErkrankten"></a>

`GET /demenziell-erkrankte/{demenziellErkrankterId}/kontaktpersonen`

*Alle Kontaktpersonen eines Demenziell Erkrankten ausgeben*

<h3 id="getallkontaktpersonenfordemenziellerkrankten-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|demenziellErkrankterId|path|string|true|ID des Demenziell Erkrankten|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string",
    "vorname": "string",
    "telefonnummer": "string",
    "aktiv": true
  }
]
```

> 404 Response

<h3 id="getallkontaktpersonenfordemenziellerkrankten-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Liste aller Kontaktpersonen eines Demenziell Erkrankten wird ausgegeben|Inline|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Demenziell Erkrankter mit gegebener ID existiert nicht|string|

<h3 id="getallkontaktpersonenfordemenziellerkrankten-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[Kontaktperson](#schemakontaktperson)]|false|none|none|
|» id|string|false|none|none|
|» name|string|false|none|none|
|» vorname|string|false|none|none|
|» telefonnummer|string|false|none|none|
|» aktiv|boolean|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## createKontaktpersonForDemenziellErkrankten

<a id="opIdcreateKontaktpersonForDemenziellErkrankten"></a>

`POST /demenziell-erkrankte/{demenziellErkrankterId}/kontaktpersonen`

*Kontaktpersonen für Demenziell Erkrankten anlegen*

> Body parameter

<h3 id="createkontaktpersonfordemenziellerkrankten-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|kontaktperson|undefined|any|true|Kontaktperson des Demenziell Erkrankten|
|demenziellErkrankterId|path|string|true|ID des Demenziell Erkrankten|
|body|body|[KontaktpersonDTO](#schemakontaktpersondto)|false|none|
|» id|body|string|false|none|
|» name|body|string|false|none|
|» vorname|body|string|false|none|
|» telefonnummer|body|string|false|none|
|» aktiv|body|boolean|false|none|

> Example responses

> 201 Response

```json
{
  "id": "string",
  "name": "string",
  "vorname": "string",
  "telefonnummer": "string",
  "aktiv": true
}
```

> 404 Response

<h3 id="createkontaktpersonfordemenziellerkrankten-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Kontaktperson wird angelegt und ausgegeben|[Kontaktperson](#schemakontaktperson)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Demenziell Erkrankter mit gegebener ID existiert nicht|string|

<aside class="success">
This operation does not require authentication
</aside>

## getAllDemenziellErkrankte

<a id="opIdgetAllDemenziellErkrankte"></a>

`GET /demenziell-erkrankte`

*Alle Demenziell Erkrankten ausgeben*

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string",
    "vorname": "string",
    "zustimmung": true,
    "kontaktpersonen": [
      {
        "id": "string",
        "name": "string",
        "vorname": "string",
        "telefonnummer": "string",
        "aktiv": true
      }
    ],
    "positionssender": [
      {
        "id": "string",
        "letzteWartung": "2020-01-19T18:25:24Z"
      }
    ]
  }
]
```

<h3 id="getalldemenziellerkrankte-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Liste aller Demenziell Erkrankten wir ausgegeben|Inline|

<h3 id="getalldemenziellerkrankte-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[DemenziellErkrankter](#schemademenziellerkrankter)]|false|none|none|
|» id|string|false|none|none|
|» name|string|false|none|none|
|» vorname|string|false|none|none|
|» zustimmung|boolean|false|none|none|
|» kontaktpersonen|[[Kontaktperson](#schemakontaktperson)]|false|none|none|
|»» id|string|false|none|none|
|»» name|string|false|none|none|
|»» vorname|string|false|none|none|
|»» telefonnummer|string|false|none|none|
|»» aktiv|boolean|false|none|none|
|» positionssender|[[Positionssender](#schemapositionssender)]|false|none|none|
|»» id|string|false|none|none|
|»» letzteWartung|string(date-time)|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## createDemenziellErkrankter

<a id="opIdcreateDemenziellErkrankter"></a>

`POST /demenziell-erkrankte`

*Demenziell Erkrankten anlegen*

> Body parameter

<h3 id="createdemenziellerkrankter-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|DemenziellErkrankter|undefined|any|true|Demenziell Erkrankter|
|body|body|[DemenziellErkrankterDTO](#schemademenziellerkrankterdto)|false|none|
|» id|body|string|false|none|
|» name|body|string|false|none|
|» vorname|body|string|false|none|
|» zustimmung|body|boolean|false|none|
|» kontaktpersonen|body|[[Kontaktperson](#schemakontaktperson)]|false|none|
|»» id|body|string|false|none|
|»» name|body|string|false|none|
|»» vorname|body|string|false|none|
|»» telefonnummer|body|string|false|none|
|»» aktiv|body|boolean|false|none|
|» positionssender|body|[[Positionssender](#schemapositionssender)]|false|none|
|»» id|body|string|false|none|
|»» letzteWartung|body|string(date-time)|false|none|

> Example responses

> 201 Response

```json
{
  "id": "string",
  "name": "string",
  "vorname": "string",
  "zustimmung": true,
  "kontaktpersonen": [
    {
      "id": "string",
      "name": "string",
      "vorname": "string",
      "telefonnummer": "string",
      "aktiv": true
    }
  ],
  "positionssender": [
    {
      "id": "string",
      "letzteWartung": "2020-01-19T18:25:24Z"
    }
  ]
}
```

<h3 id="createdemenziellerkrankter-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Demenziell Erkrankter wird angelegt und ausgegeben|[DemenziellErkrankter](#schemademenziellerkrankter)|

<aside class="success">
This operation does not require authentication
</aside>

## getDemenziellErkrankterById

<a id="opIdgetDemenziellErkrankterById"></a>

`GET /demenziell-erkrankte/{id}`

*Demenziell Erkrankten mit ID ausgeben*

<h3 id="getdemenziellerkrankterbyid-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|string|true|ID des Demenziell Erkrankten|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "name": "string",
  "vorname": "string",
  "zustimmung": true,
  "kontaktpersonen": [
    {
      "id": "string",
      "name": "string",
      "vorname": "string",
      "telefonnummer": "string",
      "aktiv": true
    }
  ],
  "positionssender": [
    {
      "id": "string",
      "letzteWartung": "2020-01-19T18:25:24Z"
    }
  ]
}
```

> 404 Response

<h3 id="getdemenziellerkrankterbyid-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Demenziell Erkrankter mit gegebener ID wird ausgegeben|[DemenziellErkrankter](#schemademenziellerkrankter)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Demenziell Erkrankter mit gegebener ID existiert nicht|string|

<aside class="success">
This operation does not require authentication
</aside>

## updateDemenziellErkrankter

<a id="opIdupdateDemenziellErkrankter"></a>

`PUT /demenziell-erkrankte/{id}`

*Demenziell Erkrankten mit ID aktualisieren*

> Body parameter

<h3 id="updatedemenziellerkrankter-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|DemenziellErkrankter|undefined|any|true|Demenziell Erkrankter|
|id|path|string|true|ID des Demenziell Erkrankten|
|body|body|[DemenziellErkrankterDTO](#schemademenziellerkrankterdto)|false|none|
|» id|body|string|false|none|
|» name|body|string|false|none|
|» vorname|body|string|false|none|
|» zustimmung|body|boolean|false|none|
|» kontaktpersonen|body|[[Kontaktperson](#schemakontaktperson)]|false|none|
|»» id|body|string|false|none|
|»» name|body|string|false|none|
|»» vorname|body|string|false|none|
|»» telefonnummer|body|string|false|none|
|»» aktiv|body|boolean|false|none|
|» positionssender|body|[[Positionssender](#schemapositionssender)]|false|none|
|»» id|body|string|false|none|
|»» letzteWartung|body|string(date-time)|false|none|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "name": "string",
  "vorname": "string",
  "zustimmung": true,
  "kontaktpersonen": [
    {
      "id": "string",
      "name": "string",
      "vorname": "string",
      "telefonnummer": "string",
      "aktiv": true
    }
  ],
  "positionssender": [
    {
      "id": "string",
      "letzteWartung": "2020-01-19T18:25:24Z"
    }
  ]
}
```

<h3 id="updatedemenziellerkrankter-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Demenziell Erkrankter mit gegebener ID wird aktualisiert und ausgegeben|[DemenziellErkrankter](#schemademenziellerkrankter)|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Demenziell Erkrankter mit gegebener ID wird angelegt und ausgegeben|[DemenziellErkrankter](#schemademenziellerkrankter)|

<aside class="success">
This operation does not require authentication
</aside>

## deleteDemenziellErkrankterById

<a id="opIddeleteDemenziellErkrankterById"></a>

`DELETE /demenziell-erkrankte/{id}`

*Demenziell Erkrankten mit ID löschen*

<h3 id="deletedemenziellerkrankterbyid-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|string|true|ID des Demenziell Erkrankten|

<h3 id="deletedemenziellerkrankterbyid-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|Demenziell Erkrankter mit gegebener ID wird gelöscht|None|

<aside class="success">
This operation does not require authentication
</aside>

# Schemas

<h2 id="tocSpositionssender">Positionssender</h2>

<a id="schemapositionssender"></a>

```json
{
  "id": "string",
  "letzteWartung": "2020-01-19T18:25:24Z"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|false|none|none|
|letzteWartung|string(date-time)|false|none|none|

<h2 id="tocSpositionssenderdto">PositionssenderDTO</h2>

<a id="schemapositionssenderdto"></a>

```json
{
  "id": "string",
  "letzteWartung": "2020-01-19T18:25:24Z"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|false|none|none|
|letzteWartung|string(date-time)|false|none|none|

<h2 id="tocSkontaktperson">Kontaktperson</h2>

<a id="schemakontaktperson"></a>

```json
{
  "id": "string",
  "name": "string",
  "vorname": "string",
  "telefonnummer": "string",
  "aktiv": true
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|false|none|none|
|name|string|false|none|none|
|vorname|string|false|none|none|
|telefonnummer|string|false|none|none|
|aktiv|boolean|false|none|none|

<h2 id="tocSkontaktpersondto">KontaktpersonDTO</h2>

<a id="schemakontaktpersondto"></a>

```json
{
  "id": "string",
  "name": "string",
  "vorname": "string",
  "telefonnummer": "string",
  "aktiv": true
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|false|none|none|
|name|string|false|none|none|
|vorname|string|false|none|none|
|telefonnummer|string|false|none|none|
|aktiv|boolean|false|none|none|

<h2 id="tocSdemenziellerkrankter">DemenziellErkrankter</h2>

<a id="schemademenziellerkrankter"></a>

```json
{
  "id": "string",
  "name": "string",
  "vorname": "string",
  "zustimmung": true,
  "kontaktpersonen": [
    {
      "id": "string",
      "name": "string",
      "vorname": "string",
      "telefonnummer": "string",
      "aktiv": true
    }
  ],
  "positionssender": [
    {
      "id": "string",
      "letzteWartung": "2020-01-19T18:25:24Z"
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|false|none|none|
|name|string|false|none|none|
|vorname|string|false|none|none|
|zustimmung|boolean|false|none|none|
|kontaktpersonen|[[Kontaktperson](#schemakontaktperson)]|false|none|none|
|positionssender|[[Positionssender](#schemapositionssender)]|false|none|none|

<h2 id="tocSdemenziellerkrankterdto">DemenziellErkrankterDTO</h2>

<a id="schemademenziellerkrankterdto"></a>

```json
{
  "id": "string",
  "name": "string",
  "vorname": "string",
  "zustimmung": true,
  "kontaktpersonen": [
    {
      "id": "string",
      "name": "string",
      "vorname": "string",
      "telefonnummer": "string",
      "aktiv": true
    }
  ],
  "positionssender": [
    {
      "id": "string",
      "letzteWartung": "2020-01-19T18:25:24Z"
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|false|none|none|
|name|string|false|none|none|
|vorname|string|false|none|none|
|zustimmung|boolean|false|none|none|
|kontaktpersonen|[[Kontaktperson](#schemakontaktperson)]|false|none|none|
|positionssender|[[Positionssender](#schemapositionssender)]|false|none|none|

