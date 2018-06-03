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