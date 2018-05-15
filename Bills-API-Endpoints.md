## `[HTTP GET]` Get Bill List 
Endpoint: `Api/v2/Bills`

<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Field</b></th>
    <th class="tg-yw4l"><b>DataType</b></th>
    <th class="tg-yw4l"><b>Optional</b></th>
    <th class="tg-yw4l"><b>Description</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">Id</td>
    <td class="tg-yw4l">int</td>
    <td class="tg-yw4l">yes</td>
    <td class="tg-yw4l">Optional Field that returns a single bill for the given Id instead of the entire bill list</td>
  </tr>
</table>

## `[HTTP POST]` Add Bill
Endpoint: `Api/v2/Bills`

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
    <td class="tg-yw4l">List<int></td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">A list of the associated ids for all existing people whom the bill belongs to</td>
  </tr>
  <tr>
    <td class="tg-yw4l">RecurringType</td>
    <td class="tg-yw4l">int</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">An enum integer representing the [Recurring Type](https://github.com/Flave229/SaltVault/wiki/Enumerables) of the bill</td>
  </tr>
</table>