This is a bit of a longer post, but if you want to send custom data into the cloud, the solution described here will let you do it. To answer the first and obvious question, why?&nbsp; Simply put, this solution is only sending a minimal amount of security events into Log Analytics. <a href="https://docs.microsoft.com/en-us/azure/sentinel/connect-windows-security-events?tabs=LAA">You can find the full list here</a>, and you will quickly notice that we aren’t sending everything there. Given that cost is a primary reason why people may want this, I felt it wise to allow the user of the product to have more control over what does and does not go into the cloud. If you want to send more data in the cloud, then this post is for you. There are also reasons outside of security that you may want to consider doing this. Azure Monitor, for instance can tap into the same Log Analytics workspace… so if you want Azure Monitor to alert off of a non security event, you can use this same concept to selectively forward those alerts and/or events into the cloud.

Prior to this week, there really wasn’t much in terms of options to pick and choose what goes into the cloud. Unfortunately, for customers that want some control over the data they send into Log Analytics, one will need to have a basic understanding of XML, as the options to do this are not exposed via the SCOM console, and the alert mechanism wasn’t even a public write action that could be referenced by other authors.

That said, with the On Prem Security Monitoring for Sentinel solution, we now have an option. First, <a href="https://MonitoringGuys.com">with the help of Tyson Paul</a>, we were able to identify the correct libraries to use. We then took the internal only XML and created a public module in this solution that can be referenced by any author. It will create a dependency on the On Prem Security Monitoring for Sentinel solution, but that XML is also reusable, so you can grab it yourself if you’d rather not install this solution. If that’s the direction you want to go, do the following

First, export a copy of On Prem Security Monitoring for Sentinel to XML. I would note that hopefully, the full XML will be published on systemcenter.wiki, but for now, that’s what you’ll need to do.

Second, copy the XML from the following modules and insert into your management pack.<font color="#ff0000"><strong> I would recommend doing a find and replace to change the IDs if you do this so as not to run into namespace issues</strong>.</font>
<ul>
 	<li>SecurityMonitoringForSentinel.GenericAlertMapper</li>
 	<li>SecurityMonitoringForSentinel.WriteAlertToCloud</li>
</ul>
Note in that scenario, there are dependencies, so you’ll need to have your aliases correct in order to get that to work… at that point, you can use the write alert to cloud as a write action for any of your custom rules/monitors that generate alerts.

That’s the hard way in my opinion <img class="wlEmoticon wlEmoticon-smile" style="border-style:none;" alt="Smile" src="http://nathangau.files.wordpress.com/2021/10/wlemoticon-smile.png">&nbsp; If you’re comfortable using the On Prem Security Monitoring for Sentinel, you can simply paste the following write actions and change the highlighted aliases to match your references.

For event collection:
<table cellspacing="0" cellpadding="2" width="400" border="0">
<tbody>
<tr>
<td valign="top" width="400">&lt;WriteAction ID="CloudEvent" TypeID="<font style="background-color:#ffff00;">MIT</font>!Microsoft.SystemCenter.CollectCloudGenericEvent"&gt;</td>
</tr>
</tbody>
</table>
Note that MIT is the alias I’m using for the Microsoft.IntelligencePacks.Types management pack. It’s downloaded when you connect SCOM to Log Analytics. You wont’ find this publicly available for download anywhere.

For alerts:
<table cellspacing="0" cellpadding="2" width="400" border="0">
<tbody>
<tr>
<td valign="top" width="400">&lt;WriteAction ID="CloudAlert" TypeID="<font style="background-color:#ffff00;">Security</font>!SecurityMonitoringForSentinel.WriteAlertToCloud"&gt;
&nbsp; &lt;Priority&gt;1&lt;/Priority&gt;
&nbsp; &lt;Severity&gt;2&lt;/Severity&gt;
&nbsp; &lt;AlertMessageId&gt;$MPElement[Name="<font style="background-color:#ffff00;">&lt;YourCustomAlertName&gt;</font>"]$&lt;/AlertMessageId&gt;
&nbsp; &lt;AlertParameters&gt;&nbsp;&nbsp;&nbsp; &lt;/AlertParameters&gt;
&nbsp; &lt;Suppression&gt; &lt;/Suppression&gt;
&lt;/WriteAction&gt;</td>
</tr>
</tbody>
</table>
There is a bit more more to unpack for alerts. Security is the alias for the On Prem Security Monitoring for Sentinel MP. You may need to change that accordingly. Your custom alert will have it’s own custom name and if you want the same alert message to go into Sentinel, you’ll need to use that. Obviously things like custom fields, alert parameters, priority, severity, and suppression are all configurable. You can use the same fields in the SCOM alert if you’d like. This will work. What I did was to copy the write action for the alert that I had written for SCOM into a second write action. I then replaced the write action ID tag with the one in the above box. It really depends on how you want to customize it. I’m pretty lazy, so that was my solution.

I have included a sample management pack in the SCOM portion of the repository should you want to do this.