# Registrierung 1.0.0 documentation



Der Registierungs Service erlaub es dementiell Erkrankte im System
* anzulegen
* zu verändern
* zu löschen

Die Aktionen lösen Ereignisse aus die hier weitergehend beschrieben werden.


## Table of Contents



* [Servers](#servers)


* [Channels](#channels)





<a name="servers"></a>
## Servers

<table>
  <thead>
    <tr>
      <th>URL</th>
      <th>Protocol</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
  <tr>
      <td>kafka-1</td>
      <td>kafka</td>
      <td>Eventing Service</td>
    </tr>
    <tr>
      <td colspan="3">
        <details>
          <summary>URL Variables</summary>
          <table>
            <thead>
              <tr>
                <th>Name</th>
                <th>Default value</th>
                <th>Possible values</th>
                <th>Description</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td>port</td>
                <td>
                    9092
                  </td>
                <td>
                    Any
                  </td>
                <td></td>
              </tr>
              </tbody>
          </table>
        </details>
      </td>
    </tr>
    <tr>
      <td>kafka-2</td>
      <td>kafka</td>
      <td>Eventing Service</td>
    </tr>
    <tr>
      <td colspan="3">
        <details>
          <summary>URL Variables</summary>
          <table>
            <thead>
              <tr>
                <th>Name</th>
                <th>Default value</th>
                <th>Possible values</th>
                <th>Description</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td>port</td>
                <td>
                    9092
                  </td>
                <td>
                    Any
                  </td>
                <td></td>
              </tr>
              </tbody>
          </table>
        </details>
      </td>
    </tr>
    <tr>
      <td>kafka-3</td>
      <td>kafka</td>
      <td>Eventing Service</td>
    </tr>
    <tr>
      <td colspan="3">
        <details>
          <summary>URL Variables</summary>
          <table>
            <thead>
              <tr>
                <th>Name</th>
                <th>Default value</th>
                <th>Possible values</th>
                <th>Description</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td>port</td>
                <td>
                    9092
                  </td>
                <td>
                    Any
                  </td>
                <td></td>
              </tr>
              </tbody>
          </table>
        </details>
      </td>
    </tr>
    </tbody>
</table>






## Channels



<a name="channel-team1/demenziellErkrankte"></a>


Über das Topic werden neue Registrierungen und Änderungen zu bereits Registrieren demenziell Erkrankten bekannt gegeben.




#### Channel Parameters







###  `publish` team1/demenziellErkrankte

#### Message


Accepts **one of** the following messages:##### Message #1


Information über einen neu im System Registrierten demenziell Erkrankten







##### Payload




<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Description</th>
      <th>Accepted values</th>
    </tr>
  </thead>
  <tbody>
    
      
<tr>
  <td>id </td>
  <td>string</td>
  <td><p>Einzigartiger Identifizierer der erkrankten Person</p>
</td>
  <td><em>Any</em></td>
</tr>







    
      
<tr>
  <td>name </td>
  <td>string</td>
  <td><p>Nachname der erkrankten Person</p>
</td>
  <td><em>Any</em></td>
</tr>







    
      
<tr>
  <td>vorname </td>
  <td>string</td>
  <td><p>Vorname der erkrankten Person</p>
</td>
  <td><em>Any</em></td>
</tr>







    
      
<tr>
  <td>kontaktpersonen </td>
  <td>array</td>
  <td>
    <table>
      <tr>
        <td>id</td>
        <td>String</td>
        <td><p>Eindeutiger Identifizierer</p></td>
      </tr>
      <tr>
        <td>vorname</td>
        <td>String</td>
        <td><p>Vorname der Kontaktperson</p></td>
      </tr>
      <tr>
        <td>nachname</td>
        <td>String</td>
        <td><p>Nachname der Kontaktperson</p></td>
      </tr>
      <tr>
        <td>telefonnummer</td>
        <td>String</td>
        <td><p>Telefonnummer der Kontaktperson</p></td>
      </tr>
    </table></td>
  <td><em>Any</em></td>
</tr>

<tr>
  <td>positionssender</td>
  <td>array</td>
  <td>
    <table>
      <tr>
        <td>id</td>
        <td>String</td>
        <td><p>Eindeutiger Identifizierer</p></td>
      </tr>
      <tr>
        <td>letzteWartung</td>
        <td>Date</td>
        <td><p>Datum der letzten Wartung des Senders</p></td>
      </tr>
    </table></td>
  <td><em>Any</em></td>
</tr>





    
  </tbody>
</table>



###### Example of payload _(generated)_

```json
{
  "id": "string",
  "name": "string",
  "vorname": "string",
  "kontaktpersonen": [],
  "positionssender": []
}
```





##### Message #2


Information über eine Änderung eines im System hinterlegeten demenziell Erkrankten







##### Payload




<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Description</th>
      <th>Accepted values</th>
    </tr>
  </thead>
  <tbody>
    
      
<tr>
  <td>id </td>
  <td>string</td>
  <td><p>Einzigartiger Identifizierer der erkrankten Person</p>
</td>
  <td><em>Any</em></td>
</tr>







    
      
<tr>
  <td>name </td>
  <td>string</td>
  <td><p>Nachname der erkrankten Person</p>
</td>
  <td><em>Any</em></td>
</tr>







    
      
<tr>
  <td>vorname </td>
  <td>string</td>
  <td><p>Vorname der erkrankten Person</p>
</td>
  <td><em>Any</em></td>
</tr>







    
      
<tr>
  <td>kontaktpersonen </td>
  <td>array</td>
  <td>
    <table>
      <tr>
        <td>id</td>
        <td>String</td>
        <td><p>Eindeutiger Identifizierer</p></td>
      </tr>
      <tr>
        <td>vorname</td>
        <td>String</td>
        <td><p>Vorname der Kontaktperson</p></td>
      </tr>
      <tr>
        <td>nachname</td>
        <td>String</td>
        <td><p>Nachname der Kontaktperson</p></td>
      </tr>
      <tr>
        <td>telefonnummer</td>
        <td>String</td>
        <td><p>Telefonnummer der Kontaktperson</p></td>
      </tr>
    </table></td>
  <td><em>Any</em></td>
</tr>



<tr>
  <td>positionssender</td>
  <td>array</td>
  <td>
    <table>
      <tr>
        <td>id</td>
        <td>String</td>
        <td><p>Eindeutiger Identifizierer</p></td>
      </tr>
      <tr>
        <td>letzteWartung</td>
        <td>Date</td>
        <td><p>Datum der letzten Wartung des Senders</p></td>
      </tr>
    </table></td>
  <td><em>Any</em></td>
</tr>




    
  </tbody>
</table>



###### Example of payload _(generated)_

```json
{
  "id": "string",
  "name": "string",
  "vorname": "string",
  "kontakPerson": [],
  "positionssender": []
}
```





##### Message #3


Information über die Löschung eines demenziell Erkrankten im System







##### Payload




<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Description</th>
      <th>Accepted values</th>
    </tr>
  </thead>
  <tbody>
    
      
<tr>
  <td>Message Payload </td>
  <td></td>
  <td></td>
  <td><em>Any</em></td>
</tr>







    
  </tbody>
</table>



###### Example of payload _(generated)_

```json
""
```