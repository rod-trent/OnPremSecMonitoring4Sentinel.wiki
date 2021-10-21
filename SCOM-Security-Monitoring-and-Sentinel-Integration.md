<p></p>

<!-- wp:heading {"level":1} -->
<h1></h1>
<!-- /wp:heading -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p><a href="https://www.catapultsystems.com/author/cfuller/">Cameron Fuller at Catapult Systems</a> reached out to me during SCOMathon 2021 with an idea of how to integrate Security Monitoring and Sentinel. This has been on my bucket list for a while, but learning the KQL piece and creating the necessary workbooks and/or playbooks would be a pretty massive undertaking at this point, not to mention a learning curve. Fortunately he had a much better way. For the last couple months I’ve been working with him and <a href="https://azurecloudai.blog/author/rodtrent759/">Rod Trent</a> to make this a reality and I can finally say that we have a finished product. You will need to do a migration to get that to work as the cloud version of this solution has a dependency on a management pack obtained from connecting SCOM to Log Analytics.</p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p>A couple things that are very important to note.&nbsp;&nbsp; I chose to release this as two separate products. If you’re currently using Security Monitoring, you’ll need to remove it and install On Prem Security Monitoring for Sentinel. This won’t be a major lift for your SCOM team. I intentionally kept the namespaces the same so that all you have to do is change the management pack reference in your customizations management pack(s).</p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p>The original version and Sentinel versions are nearly identical in what they do. There are no features in the on-prem version that are missing from the version that integrates with Azure.&nbsp; The alerts and events are the same, which is good. The only real difference is that the Sentinel version will send the alert and corresponding events to the cloud as well as to your SCOM console. <strong>There are a few additional features to the Sentinel version which will be documented here</strong>. By default logon events and 4688 events are being forwarded to the cloud only, not to the db/dw. Additional rules are also disabled by default to forward other events required by Sentinel, and I’ve included an unsealed MP enabling them if this is something you are interested in. Also, I’ve enabled SCOM’s syslog capabilities with this solution. I’ll keep a running list of this management pack’s features here.</p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p>It is also worth noting that I intentionally designed this solution so that it cannot run side by side. There’s a reason for this, namely that security monitoring is already combing security logs which is something SCOM doesn’t do well. We saw what happened with the 2019 UR 3 patch, and while I could have changed the namespace to allow it, it would also have meant plenty of rework, and duplicate collection/alerting rules. I didn’t like that, so you’re going to use one or the other. If you’re already connected to Log Analytics, you have the ability to put this data in Sentinel using the OnPremSecurityMonitoringForSentinel management pack.</p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p>Before going into the details of the how, I want to emphasize the value proposition for this management pack. Simply put, Sentinel charges by data ingested. This is a blocker to Sentinel adoption because ingesting security log data across hundreds if not thousands of servers CAN GET VERY EXPENSIVE. Much of what I’m looking for in Security Monitoring is already in Sentinel, and of course Sentinel can do far more than SCOM can and looks for far more indicators that what I’ve written in this solution. Because of this, I think the value proposition for this management pack is enormous. What we are effectively doing with this solution is applying an inbound filter to data being put into Sentinel. Instead of sending everything and letting Sentinel do its thing, we’re sending a lot less data into the cloud, essentially allowing you the customer to do a much more inexpensive try before you buy so to speak while still giving Sentinel a lot of very relevant data. I would personally still argue that there’s value in sending all data into Sentinel, or at the very least your domain controllers, because with question it’s looking for far more than what’s in this management pack, not to mention that it can correlate and alert off of the data in ways that SCOM cannot do. Then again, I’m both a Microsoft employee and a share holder, so take my little conflict of interest with a grain of salt. <img alt="Smile" src=""></p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p>In summary, it does allow you to put a lot of relevant data into Sentinel. It certainly doesn’t include everything, but it does give Sentinel a window into your on-prem environment that you may not currently have at a fraction of the cost.</p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p><a href="https://github.com/rod-trent/OnPremSecMonitoring4Sentinel" rel="noreferrer noopener" target="_blank">You can find the download here.</a></p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p><a href="https://nathangau.wordpress.com/2021/10/20/installing-and-configuring-on-prem-security-monitoring-for-sentinel-integration/">You can find the install instructions here</a>.</p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p><a href="https://nathangau.wordpress.com/2021/10/20/on-prem-security-monitoring-for-sentinel-management-pack-summary/" rel="noreferrer noopener" target="_blank">You can find the documentation here.</a></p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p><a href="https://azurecloudai.blog/2021/10/20/announcing-the-on-prem-security-monitoring-for-sentinel-solution/" rel="noreferrer noopener" target="_blank">You can find Rod's documentation here.</a></p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p><a href="https://www.catapultsystems.com/blogs/integrating-on-prem-security-information-to-azure-sentinel-via-scom/" rel="noreferrer noopener" target="_blank">You can find Cameron's post here</a>.</p> <p>
<!-- /wp:paragraph -->

<p></p>