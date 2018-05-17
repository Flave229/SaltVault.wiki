## `[HTTP GET]` Get Shopping List 
Endpoint: `Api/v2/Shopping`

### Request
No request body required.

### Response
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Field</b></th>
    <th class="tg-yw4l"><b>DataType</b></th>
    <th class="tg-yw4l"><b>Description</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">ShoppingList</td>
    <td class="tg-yw4l">List of [[Item|Item]]</td>
    <td class="tg-yw4l">Returns a list of all the shopping items</td>
  </tr>
</table>

***

## `[HTTP POST]` Add Shopping Item
Endpoint: `Api/v2/Shopping`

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
    <td class="tg-yw4l">The name of the shopping item that will appear on the Shopping page</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Added</td>
    <td class="tg-yw4l">DateTime</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">The time the item was added</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AddedBy</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">The id of the person who added the item</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ItemFor</td>
    <td class="tg-yw4l">List of integers</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">A list of the associated ids for all people whom the item is being purchased for</td>
  </tr>
</table>

### Response
The typical [[Communication Response|CommunicationResponse]] is given back to the user

***

## `[HTTP PATCH]` Update Shopping Item
Endpoint: `Api/v2/Shopping`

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
    <td class="tg-yw4l">The id of the item being updated</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Name</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">yes</td>
    <td class="tg-yw4l">Updated name of the shopping item. If this is not sent, the previous name is preserved</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Purchased</td>
    <td class="tg-yw4l">boolean</td>
    <td class="tg-yw4l">yes</td>
    <td class="tg-yw4l">Flag which describes if the item has been purcahsed. If this is not sent, the previous amount is preserved</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ItemFor</td>
    <td class="tg-yw4l">List of integers</td>
    <td class="tg-yw4l">yes</td>
    <td class="tg-yw4l">Updated list of ids for the people linked to the item. If this is not sent, the previous people are preserved</td>
  </tr>
</table>

### Response
The typical [[Communication Response|CommunicationResponse]] is given back to the user

***

## `[HTTP DELETE]` Delete Shopping Item
Endpoint: `Api/v2/Shopping`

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
    <td class="tg-yw4l">Id for the item being deleted</td>
  </tr>
</table>

### Response
The typical [[Communication Response|CommunicationResponse]] is given back to the user