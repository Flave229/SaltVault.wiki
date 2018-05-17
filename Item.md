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
    <td class="tg-yw4l">A unique identifier for each individual Shopping Item</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Name</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">The name of the Shopping Item</td>
  </tr>
  <tr>
    <td class="tg-yw4l">DateAdded</td>
    <td class="tg-yw4l">DateTime</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">The date the item was added by the user</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AddedByImage</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">The url to the image of the user the item was added by</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AddedBy</td>
    <td class="tg-yw4l">[[Person|Person]]</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">The person the Shopping Item was added by</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AddedForImages</td>
    <td class="tg-yw4l">List of strings</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">The urls to the images of the people the Shopping Item is being purchased for</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AddedFor</td>
    <td class="tg-yw4l">List of [[People|Person]]</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">The people the Shopping Item is being purchased for</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Purchased</td>
    <td class="tg-yw4l">boolean</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">Flag describing if the item has been purchased</td>
  </tr>
</table>