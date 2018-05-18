## `[HTTP GET]` Get To Do List 
Endpoint: `Api/v2/LogIn`

### Request
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Field</b></th>
    <th class="tg-yw4l"><b>DataType</b></th>
    <th class="tg-yw4l"><b>Optional</b></th>
    <th class="tg-yw4l"><b>Description</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">Token</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">The google client token provided when a user signs into the app</td>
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
    <td class="tg-yw4l">SessionId</td>
    <td class="tg-yw4l">Guid</td>
    <td class="tg-yw4l">The current session ID for the user. This will be used in subsequent requests by the user</td>
  </tr>
  <tr>
    <td class="tg-yw4l">NewUser</td>
    <td class="tg-yw4l">boolean</td>
    <td class="tg-yw4l">A flag describing if the user is new or if they already existed in the database</td>
  </tr>
</table>