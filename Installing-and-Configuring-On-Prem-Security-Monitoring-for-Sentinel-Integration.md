Step 1, if you haven’t already done this, connect your SCOM environment to a Log Analytics Workspace. You will also need to add your SCOM management server(s) as managed computers in order to ensure that they send data into the cloud.





Step 2, From Log Analytics, add the Alert Management solution to your workspace.  You can find it doing a search for Operations Manager in the solutions section of Log Analytics.





Step 3, back up your security monitoring overrides management pack(s)

Step 4, uninstall Security Monitoring

Step 5, Install On Prem Security Monitoring for Sentinel. Optionally, add the  unsealed management pack to enable forwarding of security events specifically required by Sentinel. This will potentially add some costs to the deployment, but it should remain considerably lower than if you configured the Microsoft Monitoring Agent to talk directly to Log Analytics as is typically done today.

Step 6, Create an override of any of the rules/monitors in this pack and store in a custom MP. It doesn’t matter which one, you’re going to delete this. You simply need the management pack information in the references section of this customization.

Step 7, export this custom MP to disk and then delete it from SCOM.

Step 8, From this custom MP, you’re going to want to copy the reference information. The namespace between these MPs is the same, which means all of the rules and overrides for your original customization can be re-imported into SCOM, but you’ll need to change the refence info. This is a screenshot of what you’ll need to grab from the custom MP created in step 6. You only need the ID, Version, and Public key token info.  Copy those 3 lines highlighted (they will be different from this screenshot, so do not type them).





Step 8, edit the custom management pack exported in Step 2.  DO NOT REPLACE THE ALIAS (highlighted below), replace only the ID, Version, and Public key token info taken from the above pack. These are the same 3 items that you copied.





Step 9, re-import your old overrides management pack back into SCOM.

Step 10, import Rod’s components on the Sentinel side. He has written some really good analytics rules and had a lot more coming.

Optional. If you want to forward additional events/alerts into the cloud, review this post.

That’s it. I kept the namespaces the same between the management packs to allow for ease of migration should you choose to move in that direction. You can have this solution up and running in a few minutes time.