This object is the parent of every response given by the API. All fields listed will, therefore, be present in all responses.

<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Field</b></th>
    <th class="tg-yw4l"><b>DataType</b></th>
    <th class="tg-yw4l"><b>Description</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">Error</td>
    <td class="tg-yw4l">[[Error|Error]]</td>
    <td class="tg-yw4l">The Error</td>
  </tr>
  <tr>
    <td class="tg-yw4l">HasError</td>
    <td class="tg-yw4l">boolean</td>
    <td class="tg-yw4l">A flag checking if the response contains an error. This is a faster and clearer check than seeing if the Error field is null</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Notifications</td>
    <td class="tg-yw4l">List of strings</td>
    <td class="tg-yw4l">Sometimes notifications are given back to the user to display relevant information. These are not used for error messages</td>
  </tr>
</table>