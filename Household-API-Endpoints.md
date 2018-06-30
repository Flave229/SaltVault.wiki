## `[HTTP GET]` Get Household
Endpoint: `Api/v2/Household`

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
    <td class="tg-yw4l">House</td>
    <td class="tg-yw4l">[[House|House]]</td>
    <td class="tg-yw4l">A House object containing all the relevent Household information</td>
  </tr>
</table>

***

## `[HTTP POST]` Add Household
Endpoint: `Api/v2/Household`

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
    <td class="tg-yw4l">The name of the House</td>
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
    <td class="tg-yw4l">The id of the newly created House</td>
  </tr>
</table>

***

## `[HTTP PATCH]` Edit Household
Endpoint: `Api/v2/Household`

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
    <td class="tg-yw4l">The id of the House</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Name</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">The name of the House</td>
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
    <td class="tg-yw4l">The id of the newly created House</td>
  </tr>
</table>

***

## `[HTTP DELETE]` Delete Household Data
Endpoint: `Api/v2/Household`

### Request
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Field</b></th>
    <th class="tg-yw4l"><b>DataType</b></th>
    <th class="tg-yw4l"><b>Optional</b></th>
    <th class="tg-yw4l"><b>Description</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">KeepHousehold</td>
    <td class="tg-yw4l">boolean</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">A boolean flag that controls if the household should be deleted or not. If true, only the data such as bills, shopping and tasks will be deleted and the Household stays. If false, the entire household is removed</td>
  </tr>
</table>

### Response
The typical [[Communication Response|CommunicationResponse]] is given back to the user

***

## `[HTTP GET]` Create Household Invite Link
Endpoint: `Api/v2/Household/InviteLink`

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
    <td class="tg-yw4l">InviteLink</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">The invite link for other users to use to join the Household</td>
  </tr>
</table>

***

## `[HTTP POST]` Add Household
Endpoint: `Api/v2/Household/InviteLink`

### Request
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Field</b></th>
    <th class="tg-yw4l"><b>DataType</b></th>
    <th class="tg-yw4l"><b>Optional</b></th>
    <th class="tg-yw4l"><b>Description</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">InviteLink</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">The invite link provided by another user to join a household</td>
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
    <td class="tg-yw4l">The id of the House you joined</td>
  </tr>
</table>