# REST Interface Specifications

## Finalized Documentation
Our Swagger REST Interface Specification can be accessed here: http://airbnski.ch:8082/ We used this for our API design, development, documentation and testing. This was produced using Swagger Code Generation to provide an API interface for the resort service that is used by the client. We used this heavily for testing as well to ensure the proper payloads were being sent and recieved.

## Initially Proposed Interface
This was the rough outline before implementation. Afterwards, we proceeded by mocking and virtualizing api specifications using [resort](https://github.com/airbnski/skiapp/blob/develop/service/resort/src/main/resources/resort.yaml) file. We used that for model and rest interface modifications and testing, evolving into our living swagger documentation. 


<table>
  <tr>
   <td><strong>Mapping</strong>
   </td>
   <td><strong>Method</strong>
   </td>
   <td><strong>Parameter</strong>
   </td>
   <td><strong>Parameter Type</strong>
   </td>
   <td><strong>Code</strong>
   </td>
   <td><strong>Returned Value</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>/resort/{longitude}/{latitude}
   </td>
   <td>GET
   </td>
   <td>longitude,
<p>
latitude
<p>
&lt;BigDecimal>
   </td>
   <td>Query
   </td>
   <td>200
   </td>
   <td>List&lt;Resort>:
<p>
id, 
<p>
name, 
<p>
website, 
<p>
skiMapLink, 
<p>
slope, 
<p>
temperature, 
<p>
weather
   </td>
   <td>Retrieve list of resorts nearby location. ONLY SWITZERLAND
   </td>
  </tr>
  <tr>
   <td>/resort/{sortBy}
   </td>
   <td>GET
   </td>
   <td>sortBy (can be distance, weather, etc)
   </td>
   <td>Query
   </td>
   <td>200
   </td>
   <td>List&lt;Resort>
   </td>
   <td>Retrieve all resorts in Switzerland
   </td>
  </tr>
  <tr>
   <td>/resort/{id}
   </td>
   <td>GET
   </td>
   <td>resortId &lt;Long>
   </td>
   <td>Query
   </td>
   <td>200
   </td>
   <td>Resort: 
<p>
resortId&lt;Long>, location&lt;coordinates>,
<p>
List&lt;Slope>,
<p>
List&lt;Lift>,
<p>
isOpen&lt;Boolean>
   </td>
   <td>Retrieve resort with ResortId
   </td>
  </tr>
  <tr>
   <td>/resort/{id}
   </td>
   <td>GET
   </td>
   <td>resortId &lt;Long>
   </td>
   <td>Query
   </td>
   <td>404
   </td>
   <td>Error: 
<p>
reason &lt;String>
   </td>
   <td>Resort with ResortId can’t be found
   </td>
  </tr>
  <tr>
   <td>/weather/{latitude},{longitude}
   </td>
   <td>GET
   </td>
   <td>longitude,
<p>
latitude
<p>
&lt;BigDecimal>
   </td>
   <td>Body
   </td>
   <td>200
   </td>
   <td>weather &lt;String>,
<p>
temp &lt;float>,
<p>
degree &lt;String>,
   </td>
   <td>Retrieve weather by coordinates 
   </td>
  </tr>
</table>

