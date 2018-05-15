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
    <td class="tg-yw4l">A unique identifier for each individual Bill</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Name</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">The name of the Bill</td>
  </tr>
  <tr>
    <td class="tg-yw4l">FullDateDue</td>
    <td class="tg-yw4l">DateTime</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">The date the Bill is due for</td>
  </tr>
  <tr>
    <td class="tg-yw4l">TotalAmount</td>
    <td class="tg-yw4l">decimal</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">The total payable amount for the Bill</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AmountPaid</td>
    <td class="tg-yw4l">decimal</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">The total amount that has already been paid towards the Bill</td>
  </tr>
  <tr>
    <td class="tg-yw4l">People</td>
    <td class="tg-yw4l">List of [[People with bill information|BillPersonDetails]]</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">The people associated with the Bill</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Payments</td>
    <td class="tg-yw4l">List of [[Payments|Payment]]</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">List of payments made towards the Bill</td>
  </tr>
  <tr>
    <td class="tg-yw4l">RecurringType</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">no</td>
    <td class="tg-yw4l">An enum integer representing the [[Recurring Type|Enumerables]] of the bill</td>
  </tr>
</table>