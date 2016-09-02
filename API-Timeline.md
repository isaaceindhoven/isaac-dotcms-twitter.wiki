## Description
Get a user's timeline. Returns a list of **CustomStatus** objects.

## Method
`$isaacTwitterTool.getTimeLine()`

## Parameters
<table>
<tr>
<th>Field</th>
<th>Type</th> 
<th>Description</th>
</tr>
<tr>
<td valign="top"><b>count</b><br><i>optional</i></td>
<td>int</td>
<td>Number of tweets to retrieve, default is set to 10.<br><br><i>Example: 100</i></td>
</tr>
<tr>
<td valign="top"><b>screenName</b><br><i>optional</i></td>
<td>String</td>
<td>Screen name of the user for which the timeline should be retrieved, default is set to configured user.<br><br><i>Example: isaaceindhoven</i></td>
</tr>
</table>

## Response
This method returns a list of **CustomStatus** objects.

## CustomStatus Fields
<table>

<tr>
<td valign="top"><b>createdAt</b></td>
<td>date</td>
</tr>

</table>