Syslog capabilities within SCOM is something that’s been around for a while, but not much has been written on the topic. Syslog is primarily used for Linux/Unix systems, but other applications/systems have this capability as well. When SCOM was built, it was given syslog capabilities, but Microsoft did not provide much in terms of documentation on how to do this. There were, however, templates in the console.

Given the idea behind this solution was to simply on-prem deployment, one of the big gaps that needed addressing is syslog, given that there really is not a good on-prem solution for syslog and Sentinel. As such, enabling this capability was a high priority for us as we developed this solution.

As it turns out, this wasn’t too hard to do. The biggest thing that I need to address is targeting. Interestingly enough, the trick to making this work is simply to create an empty group and target it for Syslog monitoring. For the record, you can find that group in the On Prem Security Monitoring for Sentinel MP.&nbsp; The name of the group is as follows:&nbsp;

On Prem Security Monitoring: Syslog Computer

If you want to create additional syslog alerts on top of what I’m documenting here, you can either target that group or create an empty group of your own. <strong>Also of note, SCOM does not care if it has discovered your system or not</strong>.&nbsp; Syslog alerts will alert regardless if you have discovered the system.

The other big thing to note is that presently there are no libraries to send Syslog events into the cloud. There were some at one time, but they’ve apparently been removed. As such, the only syslog data we can send into the cloud is alert data.

From the client side, all you need to do is tell systems using syslog to send their syslog events to your SCOM management server. That’s it. There’s also a <a href="https://github.com/poshsecurity/Posh-SYSLOG#:~:text=Posh-SYSLOG%201%20Description.%20A%20module%20for%20sending%20SYSLOG,License.%20Posh-SYSLOG%20is%20provided%20under%20the%20MIT%20license.">cool syslog PowerShell capability that you can download</a> to test.

By default, we are sending the following facilities into Azure: 4, 10, 13, and 14.

Any other facility is not being sent. If you want to send more, you’ll need to create custom alert rules and you’ll need to following the <a href="https://nathangau.wordpress.com/2021/10/20/forwarding-additional-alerts-and-or-events-into-the-cloud/">instructions in this post to send them into the cloud</a>.