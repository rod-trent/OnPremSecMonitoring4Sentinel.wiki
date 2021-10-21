<p></p>

<!-- wp:heading {"level":1} -->
<h1></h1>
<!-- /wp:heading -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p><a href="https://github.com/rod-trent/OnPremSecMonitoring4Sentinel">You can download the solution here.</a></p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p><a href="https://nathangau.wordpress.com/2021/10/20/nathan-gaus-scom-blog-delivering-a-cure-for-insomnia-since-2015-and-the-occasional-useful-article/">You can </a><a href="https://nathangau.wordpress.com/2021/10/20/installing-and-configuring-on-prem-security-monitoring-for-sentinel-integration/">f</a><a href="https://nathangau.wordpress.com/2021/10/20/nathan-gaus-scom-blog-delivering-a-cure-for-insomnia-since-2015-and-the-occasional-useful-article/">ind installation instructions here</a>.</p> <p><a href="https://nathangau.wordpress.com/2021/10/20/forwarding-additional-alerts-and-or-events-into-the-cloud/">You can find instructions for sending additional data into the cloud here</a>.</p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p>The current management pack contains all of the features of Security Monitoring. This information can be found <a href="https://nathangau.wordpress.com/2017/05/19/security-monitoring-management-pack-summary/">at this link</a>. Additional write actions are included to send alert data and event data that the MP already collects into the cloud. I am <a href="https://www.cryingcloud.com/blog/2016/07/18/writing-your-own-custom-data-collection-for-oms-using-scom-management-packs">following the work</a> done here.</p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p>The following additional features have been added to this management pack.</p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:list -->
<ul><li>SysLog Alerts are forwarded directly to the cloud as well as the SCOM console. It is only alerting off of facility 4, 10, 13, and 14 alerts as those are the security related facilities in syslog. If you want to send additional syslog facilities into the cloud, simply create a new rule in the SCOM console and target the group I created for Syslog.&nbsp; You will need to manually add the write actions as described in this post. There is no need to do any special configuration to get this working. Simply target your SCOM management server from the systems using Syslog and alerts will flow. No syslog event data is presently written to the cloud as those libraries no longer seem to exist.  </li><li>By default, 4724, 4725, and 4688 events are forwarded into the cloud.  </li><li>Additional rules have been created (but disabled) to forward minimum configuration data into Sentinel.&nbsp; <a href="https://docs.microsoft.com/en-us/azure/sentinel/connect-windows-security-events?tabs=LAA">You can find that data here</a>. The 8000 series events are not included in this because not all of these come from logs that are guaranteed to be on a server. I do highly recommend importing the unsealed management pack that I provided so&nbsp; as to get this data into Sentinel.  </li><li>All existing security monitoring monitors/rules have additional write actions to do the following:  <ul> <li>Forwards any SCOM alert to an alert in the cloud  </li><li>Forwards the event that generated the alert into the cloud. </li></ul></li></ul>
<!-- /wp:list -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p><strong>I do highly recommend taking a look at the components to this that Rod has written. They are available for download from the same location. You can find the write up on that here.</strong></p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p>That’s it for now.</p> <p>
<!-- /wp:paragraph -->

<p></p>