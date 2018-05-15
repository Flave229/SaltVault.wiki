## `[HTTP GET]` Get To Do List 
Endpoint: `Api/v2/ToDo`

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
    <td class="tg-yw4l">ToDoTasks</td>
    <td class="tg-yw4l">List of [[To Do Tasks|ToDoTask]]</td>
    <td class="tg-yw4l">A list of all the To Do Tasks</td>
  </tr>
</table>

***

## `[HTTP POST]` Add To Do Task
Endpoint: `Api/v2/ToDo`

### Request
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Field</b></th>
    <th class="tg-yw4l"><b>DataType</b></th>
    <th class="tg-yw4l"><b>Optional</b></th>
    <th class="tg-yw4l"><b>Description</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">Title</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">The name of the To Do Task that will appear on the To Do pages</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Due</td>
    <td class="tg-yw4l">DateTime</td>
    <td class="tg-yw4l">yes</td>
    <td class="tg-yw4l">Optional field to set the due date for a To Do Task item</td>
  </tr>
  <tr>
    <td class="tg-yw4l">PeopleIds</td>
    <td class="tg-yw4l">List of integers</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">A list of the associated ids for all existing people whom the To Do Task belongs to</td>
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
    <td class="tg-yw4l">The id of the newly created To Do Task</td>
  </tr>
</table>