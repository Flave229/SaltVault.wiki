## `[HTTP GET]` Get Bill List 
Endpoint: `Api/v2/Bills`

### Request (Sent as URL parameters)
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Field</b></th>
    <th class="tg-yw4l"><b>DataType</b></th>
    <th class="tg-yw4l"><b>Optional</b></th>
    <th class="tg-yw4l"><b>Description</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">id</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">yes</td>
    <td class="tg-yw4l">Optional Field that returns a single bill for the given Id instead of the entire bill list</td>
  </tr>
</table>

### Response
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Field</b></th>
    <th class="tg-yw4l"><b>DataType</b></th>
    <th class="tg-yw4l"><b>Description</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">Bills</td>
    <td class="tg-yw4l">List of [[Bills|Bill]]</td>
    <td class="tg-yw4l">Returns a list of all the bills</td>
  </tr>
</table>

***

## `[HTTP POST]` Add Bill
Endpoint: `Api/v2/Bills`

### Request
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Field</b></th>
    <th class="tg-yw4l"><b>DataType</b></th>
    <th class="tg-yw4l"><b>Optional</b></th>
    <th class="tg-yw4l"><b>Description</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">Name</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">The name of the bill that will appear on the Bill and Payment pages</td>
  </tr>
  <tr>
    <td class="tg-yw4l">TotalAmount</td>
    <td class="tg-yw4l">decimal</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">The amount due to pay for the bill</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Due</td>
    <td class="tg-yw4l">DateTime</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">The date the bill is due for</td>
  </tr>
  <tr>
    <td class="tg-yw4l">PeopleIds</td>
    <td class="tg-yw4l">List of integers</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">A list of the associated ids for all existing people whom the bill belongs to</td>
  </tr>
  <tr>
    <td class="tg-yw4l">RecurringType</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">An enum integer representing the [[Recurring Type|Enumerables]] of the bill</td>
  </tr>
</table>

### Response
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Field</b></th>
    <th class="tg-yw4l"><b>DataType</b></th>
    <th class="tg-yw4l"><b>Description</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">Id</td>
    <td class="tg-yw4l">int</td>
    <td class="tg-yw4l">The id of the newly created Bill</td>
  </tr>
</table>

***

## `[HTTP PATCH]` Update Bill
Endpoint: `Api/v2/Bills`

### Request
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Field</b></th>
    <th class="tg-yw4l"><b>DataType</b></th>
    <th class="tg-yw4l"><b>Optional</b></th>
    <th class="tg-yw4l"><b>Description</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">Id</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">The id of the bill being updated</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Name</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">yes</td>
    <td class="tg-yw4l">Updated name of the bill. If this is not sent, the previous name is preserved</td>
  </tr>
  <tr>
    <td class="tg-yw4l">TotalAmount</td>
    <td class="tg-yw4l">decimal</td>
    <td class="tg-yw4l">yes</td>
    <td class="tg-yw4l">Updated amount due for the bill. If this is not sent, the previous amount is preserved</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Due</td>
    <td class="tg-yw4l">DateTime</td>
    <td class="tg-yw4l">yes</td>
    <td class="tg-yw4l">Updated due date for the bill. If this is not sent, the previous date is preserved</td>
  </tr>
  <tr>
    <td class="tg-yw4l">PeopleIds</td>
    <td class="tg-yw4l">List of integers</td>
    <td class="tg-yw4l">yes</td>
    <td class="tg-yw4l">Updated list of ids for the people linked to the bill. If this is not sent, the previous people are preserved</td>
  </tr>
  <tr>
    <td class="tg-yw4l">RecurringType</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">yes</td>
    <td class="tg-yw4l">Updated [[Recurring Type|Enumerables]] for the bill. If this is not sent, the previous type is preserved</td>
  </tr>
</table>

### Response
The typical [[Communication Response|CommunicationResponse]] is given back to the user

***

## `[HTTP DELETE]` Delete Bill
Endpoint: `Api/v2/Bill`

### Request
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Field</b></th>
    <th class="tg-yw4l"><b>DataType</b></th>
    <th class="tg-yw4l"><b>Optional</b></th>
    <th class="tg-yw4l"><b>Description</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">Id</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">Id for the Bill being deleted</td>
  </tr>
</table>

### Response
The typical [[Communication Response|CommunicationResponse]] is given back to the user