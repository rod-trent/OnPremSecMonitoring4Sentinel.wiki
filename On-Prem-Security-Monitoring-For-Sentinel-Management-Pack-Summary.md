You can download the solution here.

You can find installation instructions here.

You can find instructions for sending additional data into the cloud here.

The current management pack contains all of the features of Security Monitoring. This information can be found at this link. Additional write actions are included to send alert data and event data that the MP already collects into the cloud. I am following the work done here.

The following additional features have been added to this management pack.

SysLog Alerts are forwarded directly to the cloud as well as the SCOM console. It is only alerting off of facility 4, 10, 13, and 14 alerts as those are the security related facilities in syslog. If you want to send additional syslog facilities into the cloud, simply create a new rule in the SCOM console and target the group I created for Syslog.  You will need to manually add the write actions as described in this post. There is no need to do any special configuration to get this working. Simply target your SCOM management server from the systems using Syslog and alerts will flow. No syslog event data is presently written to the cloud as those libraries no longer seem to exist.
By default, 4724, 4725, and 4688 events are forwarded into the cloud.
Additional rules have been created (but disabled) to forward minimum configuration data into Sentinel.  You can find that data here. The 8000 series events are not included in this because not all of these come from logs that are guaranteed to be on a server. I do highly recommend importing the unsealed management pack that I provided so  as to get this data into Sentinel.
All existing security monitoring monitors/rules have additional write actions to do the following:
Forwards any SCOM alert to an alert in the cloud
Forwards the event that generated the alert into the cloud.
I do highly recommend taking a look at the components to this that Rod has written. They are available for download from the same location. You can find the write up on that here.