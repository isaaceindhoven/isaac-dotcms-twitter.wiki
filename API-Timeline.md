## Description
Get a user's timeline. Returns a list of **CustomStatus** objects.

## Methods
`$isaacTwitterTool.getTimeLine()`<br>
`$isaacTwitterTool.getTimeLine(int count)`<br>
`$isaacTwitterTool.getTimeLine(int count, String screenName)`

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
<td>Number of tweets to retrieve, default is set to 10.</td>
</tr>
<tr>
<td valign="top"><b>screenName</b><br><i>optional</i></td>
<td>String</td>
<td>Screen name of the user for which the timeline should be retrieved, default is set to configured user.</td>
</tr>
</table>

## Response
This method returns a list of **CustomStatus** objects.

## CustomStatus Fields
<table>
<tr>
<th>Field</th>
<th>Type</th>
</tr>
<tr>
<td valign="top"><b>createdAt</b></td>
<td>date</td>
</tr>
<tr>
<td valign="top"><b>createdAt</b></td>
<td>Date</td>
</tr>
<tr>
<td valign="top"><b>id</b></td>
<td>long</td>
</tr>
<tr>
<td valign="top"><b>id_str</b></td>
<td>String</td>
</tr>
<tr>
<td valign="top"><b>text</b></td>
<td>String</td>
</tr>
<tr>
<td valign="top"><b>source</b></td>
<td>String</td>
</tr>
<tr>
<td valign="top"><b>isTruncated</b></td>
<td>boolean</td>
</tr>
<tr>
<td valign="top"><b>inReplyToStatusId</b></td>
<td>long</td>
</tr>
<tr>
<td valign="top"><b>inReplyToUserId</b></td>
<td>long</td>
</tr>
<tr>
<td valign="top"><b>isFavorited</b></td>
<td>boolean</td>
</tr>
<tr>
<td valign="top"><b>inReplyToScreenName</b></td>
<td>String</td>
</tr>
<tr>
<td valign="top"><b>geoLocation</b></td>
<td>GeoLocation</td>
</tr>
<tr>
<td valign="top"><b>place</b></td>
<td>Place</td>
</tr>
<tr>
<td valign="top"><b>retweetCount</b></td>
<td>long</td>
</tr>
<tr>
<td valign="top"><b>isPossiblySensitive</b></td>
<td>boolean</td>
</tr>
<tr>
<td valign="top"><b>isRetweet</b></td>
<td>boolean</td>
</tr>
<tr>
<td valign="top"><b>isRetweetedByMe</b></td>
<td>boolean</td>
</tr>
<tr>
<td valign="top"><b>rateLimitStatus</b></td>
<td>RateLimitStatus</td>
</tr>
<tr>
<td valign="top"><b>accessLevel</b></td>
<td>int</td>
</tr>
<tr>
<td valign="top"><b>user</b></td>
<td>User</td>
</tr>
<tr>
<td valign="top"><b>contributorsIDs</b></td>
<td>long[]</td>
</tr>
<tr>
<td valign="top"><b>retweetedStatus</b></td>
<td>Status</td>
</tr>
<tr>
<td valign="top"><b>userMentionEntities</b></td>
<td>UserMentionEntity[]</td>
</tr>
<tr>
<td valign="top"><b>urlEntities</b></td>
<td>URLEntity[]</td>
</tr>
<tr>
<td valign="top"><b>hashtagEntities</b></td>
<td>HashtagEntity[]</td>
</tr>
<tr>
<td valign="top"><b>mediaEntities</b></td>
<td>MediaEntity[]</td>
</tr>
<tr>
<td valign="top"><b>currentUserRetweetId</b></td>
<td>long</td>
</tr>
</table>