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
<td valign="top"><b>Date createdAt</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>long id</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>String id_str</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>String text</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>String source</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>boolean isTruncated</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>long inReplyToStatusId</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>long inReplyToUserId</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>boolean isFavorited</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>String inReplyToScreenName</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>GeoLocation geoLocation</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>Place place</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>long retweetCount</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>boolean isPossiblySensitive</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>boolean isRetweet</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>boolean isRetweetedByMe</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>RateLimitStatus rateLimitStatus</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>int accessLevel</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>User user</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>long[] contributorsIDs</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>Status retweetedStatus</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>UserMentionEntity[] userMentionEntities</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>URLEntity[] urlEntities</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>HashtagEntity[] hashtagEntities</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>MediaEntity[] mediaEntities</b></td>
<td></td>
</tr>
<tr>
<td valign="top"><b>long currentUserRetweetId</b></td>
<td></td>
</tr>
</table>