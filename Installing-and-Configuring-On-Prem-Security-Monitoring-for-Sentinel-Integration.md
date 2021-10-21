<p></p>

<!-- wp:heading {"level":1} -->
<h1></h1>
<!-- /wp:heading -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p>Step 1, if you haven’t already done this, connect your SCOM environment to a Log Analytics Workspace. You will also need to add your SCOM management server(s) as managed computers in order to ensure that they send data into the cloud.</p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:image {"id":503,"sizeSlug":"large","linkDestination":"custom"} -->
<figure class="wp-block-image size-large"><img src="https://nathangau.files.wordpress.com/2021/10/pic1.png?w=1024" alt="" class="wp-image-503" title="capture"/></figure>
<!-- /wp:image -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p>Step 2, From Log Analytics, add the Alert Management solution to your workspace.&nbsp; You can find it doing a search for Operations Manager in the solutions section of Log Analytics.</p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:image {"id":504,"width":838,"height":494,"sizeSlug":"large","linkDestination":"custom"} -->
<figure class="wp-block-image size-large is-resized"><img src="https://nathangau.files.wordpress.com/2021/10/picture2.png?w=624" alt="" class="wp-image-504" width="838" height="494" title="image"/></figure>
<!-- /wp:image -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p>Step 3, back up your security monitoring overrides management pack(s)</p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p>Step 4, uninstall Security Monitoring</p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p>Step 5, Install <a href="https://github.com/rod-trent/OnPremSecMonitoring4Sentinel">On Prem Security Monitoring for Sentinel</a>. Optionally, add the&nbsp; unsealed management pack to enable forwarding of security events specifically required by Sentinel. This will potentially add some costs to the deployment, but it should remain considerably lower than if you configured the Microsoft Monitoring Agent to talk directly to Log Analytics as is typically done today.</p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p>Step 6, Create an override of any of the rules/monitors in this pack and store in a custom MP. It doesn’t matter which one, you’re going to delete this. You simply need the management pack information in the references section of this customization.</p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p>Step 7, export this custom MP to disk and then delete it from SCOM.</p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p>Step 8, From this custom MP, you’re going to want to copy the reference information. The namespace between these MPs is the same, which means all of the rules and overrides for your original customization can be re-imported into SCOM, but you’ll need to change the refence info. This is a screenshot of what you’ll need to grab from the custom MP created in step 6. You only need the ID, Version, and Public key token info.&nbsp; Copy those 3 lines highlighted (they will be different from this screenshot, so do not type them).</p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:image {"id":505,"width":770,"height":620,"sizeSlug":"large","linkDestination":"custom"} -->
<figure class="wp-block-image size-large is-resized"><img src="https://nathangau.files.wordpress.com/2021/10/picture3.png?w=503" alt="" class="wp-image-505" width="770" height="620" title="image"/></figure>
<!-- /wp:image -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p>Step 8, edit the custom management pack exported in Step 2.&nbsp; DO NOT REPLACE THE ALIAS (highlighted below), replace only the ID, Version, and Public key token info taken from the above pack. These are the same 3 items that you copied.</p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:image {"id":506,"width":793,"height":676,"sizeSlug":"large","linkDestination":"custom"} -->
<figure class="wp-block-image size-large is-resized"><img src="https://nathangau.files.wordpress.com/2021/10/picture4.png?w=493" alt="" class="wp-image-506" width="793" height="676" title="image"/></figure>
<!-- /wp:image -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p>Step 9, re-import your old overrides management pack back into SCOM.</p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p>Step 10, import Rod’s components on the Sentinel side. He has written some really good analytics rules and had a lot more coming.</p> <p>Optional. If you want to forward additional events/alerts into the cloud, <a href="https://nathangau.wordpress.com/2021/10/20/forwarding-additional-alerts-and-or-events-into-the-cloud/">review this post</a>.</p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p> <p>That’s it. I kept the namespaces the same between the management packs to allow for ease of migration should you choose to move in that direction. You can have this solution up and running in a few minutes time.</p> <p>
<!-- /wp:paragraph -->

<p></p>
<p></p>

<!-- wp:paragraph -->
</p>  <p>
<!-- /wp:paragraph -->

<p></p>