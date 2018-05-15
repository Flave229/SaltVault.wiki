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
    <td class="tg-yw4l">A unique identifier for each individual Task</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Title</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">The title of the Task describing what this item is for</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Due</td>
    <td class="tg-yw4l">DateTime</td>
    <td class="tg-yw4l">yes</td>
    <td class="tg-yw4l">The date the To Do Task is due for</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Complete</td>
    <td class="tg-yw4l">boolean</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">A flag that tells the user if the task is already completed</td>
  </tr>
  <tr>
    <td class="tg-yw4l">PeopleForTask</td>
    <td class="tg-yw4l">List of [[People|Person]]</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">The people associated with the task</td>
  </tr>
</table>