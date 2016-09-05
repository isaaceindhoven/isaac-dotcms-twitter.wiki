## Description
Takes a CustomStatus object and retrieves the tweet text and formats it. It adds the text 'RT' if it is a retweet and links for all urls, tweeps and hashtags in the tweet.

## Methods
`$isaacTwitterTool.formatTweetText(CustomStatus status)`

## Parameters
<table>
<tr>
<th>Field</th>
<th>Type</th> 
<th>Description</th>
</tr>
<tr>
<td valign="top"><b>status</b><br><i>required</i></td>
<td>CustomStatus</td>
<td>CustomStatus object for which the formatted tweet needs to be returned.</td>
</tr>
</table>

## Response
Returns a formatted **[CustomStatus](https://github.com/isaaceindhoven/DotCMS-Twitter/wiki/API-Timeline#customstatus-fields)** in string format.