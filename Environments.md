<span style="background-color:rgb(255, 255, 255); color:rgb(59, 59, 59); font-size:14px; line-height:1.5">GreenGarden has built-in support for multiple environments.</span><br />
<br />
<span style="background-color:rgb(255, 255, 255); color:rgb(59, 59, 59); font-size:14px; line-height:1.5">There are three built-in environments:</span>
<ul>
	<li><span style="background-color:rgb(255, 255, 255); color:rgb(59, 59, 59); font-family:helvetica,arial,sans-serif; font-size:13px; line-height:22px">Development</span></li>
	<li><span style="background-color:rgb(255, 255, 255); color:rgb(59, 59, 59); font-family:helvetica,arial,sans-serif; font-size:13px; line-height:22px">Staging</span></li>
	<li><span style="background-color:rgb(255, 255, 255); color:rgb(59, 59, 59); font-family:helvetica,arial,sans-serif; font-size:13px; line-height:22px">Production</span></li>
</ul>
<span style="background-color:rgb(255, 255, 255); color:rgb(59, 59, 59); font-family:helvetica,arial,sans-serif; font-size:13px; line-height:22px">In this section, we&#39;ll take a look at what GreenGarden figures out on its own, and how you can configure your environments for easy switcing between them with the same codebase.</span>

<div class="doc_content" style="padding: 18px 26px 20px; border-top-width: 1px; border-top-style: dashed; border-top-color: rgb(204, 204, 204); background-color: rgb(252, 252, 252); color: rgb(34, 34, 34); font-family: Helvetica, Arial, sans-serif; font-size: 16px; line-height: 22px;">
<h2 id="automatic-base-url" style="font-size: 18px; margin-top: 0.83em; margin-bottom: 0.83em; color: rgb(59, 59, 59); border-bottom-width: 1px; border-bottom-style: solid; border-bottom-color: rgb(228, 234, 240);">Automatic Base URL</h2>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59);">GreenGarden guesses your base URL so you don&#39;t have to enter it in as a config and change it when you move from development to production. That means you can launch the same code on your localhost as well as your production server and never have to change any URL configs.</p>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59);">If you find GreenGarden is not able to guess your base URL, you can add in manually in&nbsp;<strong>system/greengarden/config/config.php</strong>&nbsp;by altering the&nbsp;<var style="background-color: rgb(236, 245, 215); text-shadow: none; padding: 2px 4px; font-family: monospace, serif; font-style: normal; color: rgb(119, 130, 91); background-position: initial initial; background-repeat: initial initial;">base_url</var>&nbsp;config;</p>

<pre style="font-family: monospace, serif; font-size: 1em; white-space: pre-wrap; word-wrap: break-word;">


<code class="php" style="font-family: monospace, serif; font-size: 11px; text-shadow: none; display: block; padding: 1em; background-color: rgb(71, 73, 73); color: rgb(209, 217, 225); border-top-left-radius: 3px; border-top-right-radius: 3px; border-bottom-right-radius: 3px; border-bottom-left-radius: 3px; background-position: initial initial; background-repeat: initial initial;"> <span class="variable" style="color:rgb(255, 204, 102)">$config</span>[<span class="string" style="color:rgb(138, 190, 183)">&#39;base_url&#39;</span>]    = <span class="string" style="color:rgb(138, 190, 183)">&#39;&#39;</span>;
</code>
</pre>

<h2 id="telling-pyrocms-what-the-current-environment-is" style="font-size: 18px; margin-top: 0.83em; margin-bottom: 0.83em; color: rgb(59, 59, 59); border-bottom-width: 1px; border-bottom-style: solid; border-bottom-color: rgb(228, 234, 240);">Telling GreenGarden What The Current Environment Is</h2>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59);">On Apache, you can tell GreenGarden what environment to load by setting a variable in your .htaccess file using the following syntax:</p>

<pre style="font-family: monospace, serif; font-size: 1em; white-space: pre-wrap; word-wrap: break-word;">


<code class="apache" style="font-family: monospace, serif; font-size: 11px; text-shadow: none; display: block; padding: 1em; background-color: rgb(71, 73, 73); color: rgb(209, 217, 225); border-top-left-radius: 3px; border-top-right-radius: 3px; border-bottom-right-radius: 3px; border-bottom-left-radius: 3px; background-position: initial initial; background-repeat: initial initial;"> <span class="keyword" style="color:rgb(204, 153, 204)">SetEnv</span> GREENGARDEN_ENV production
</code>
</pre>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59);">Once you&#39;ve done this you&#39;ll need to be careful not to copy your .htaccess back to your development server by mistake (or vice-versa).&nbsp;</p>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59);">Your choices for the value of&nbsp;<strong>GREENGARDEN_ENV</strong>&nbsp;are:</p>

<ul style="margin-top: 1em; margin-bottom: 1em; padding-top: 0px; padding-right: 0px; padding-bottom: 0px;">
	<li style="font-size: 13px; color: rgb(59, 59, 59);"><samp style="font-family: monospace, serif; font-size: 1em; background-color: rgb(245, 235, 239); text-shadow: none; padding: 2px 4px; background-position: initial initial; background-repeat: initial initial;">development</samp></li>
	<li style="font-size: 13px; color: rgb(59, 59, 59);"><samp style="font-family: monospace, serif; font-size: 1em; background-color: rgb(245, 235, 239); text-shadow: none; padding: 2px 4px; background-position: initial initial; background-repeat: initial initial;">staging</samp></li>
	<li style="font-size: 13px; color: rgb(59, 59, 59);"><samp style="font-family: monospace, serif; font-size: 1em; background-color: rgb(245, 235, 239); text-shadow: none; padding: 2px 4px; background-position: initial initial; background-repeat: initial initial;">production</samp></li>
</ul>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59);">Once you set your&nbsp;<var style="background-color: rgb(236, 245, 215); text-shadow: none; padding: 2px 4px; font-family: monospace, serif; font-style: normal; color: rgb(119, 130, 91); background-position: initial initial; background-repeat: initial initial;">GREENGARDEN_ENV</var>, GreenGarden will use that information to do things like use the right database credentials. You can also use this data in your layouts to check what environment you are running the site in.</p>

<h2 id="multiple-database-environments" style="font-size: 18px; margin-top: 0.83em; margin-bottom: 0.83em; color: rgb(59, 59, 59); border-bottom-width: 1px; border-bottom-style: solid; border-bottom-color: rgb(228, 234, 240);">Multiple Database Environments</h2>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59);">GreenGarden can also choose the database based on your environment. Let&#39;s say you have two databases - one on your local machine for development, and one on your production server. You can enter in both of the connection details into the&nbsp;<strong>system/greengarden/config/database.php</strong>&nbsp;file.</p>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59);">If you open up&nbsp;<strong>system/greengarden/config/database.php</strong>, you&#39;ll see an array of database connection configuration for each environment. For example, here is the developemnt database configuration:</p>

<pre style="font-family: monospace, serif; font-size: 1em; white-space: pre-wrap; word-wrap: break-word;">


<code class="php" style="font-family: monospace, serif; font-size: 11px; text-shadow: none; display: block; padding: 1em; background-color: rgb(71, 73, 73); color: rgb(209, 217, 225); border-top-left-radius: 3px; border-top-right-radius: 3px; border-bottom-right-radius: 3px; border-bottom-left-radius: 3px; background-position: initial initial; background-repeat: initial initial;"> <em class="comment" style="color:rgb(150, 152, 150); font-style:italic">// Development</em>
 <span class="variable" style="color:rgb(255, 204, 102)">$db</span>[DEVELOPMENT] = <span class="keyword" style="color:rgb(204, 153, 204)">array</span>(
    <span class="string" style="color:rgb(138, 190, 183)">&#39;hostname&#39;</span>      =&gt;  <span class="string" style="color:rgb(138, 190, 183)">&#39;localhost&#39;</span>,
    <span class="string" style="color:rgb(138, 190, 183)">&#39;username&#39;</span>      =&gt;  <span class="string" style="color:rgb(138, 190, 183)">&#39;root&#39;</span>,
    <span class="string" style="color:rgb(138, 190, 183)">&#39;password&#39;</span>      =&gt;  <span class="string" style="color:rgb(138, 190, 183)">&#39;&#39;</span>,
    <span class="string" style="color:rgb(138, 190, 183)">&#39;database&#39;</span>      =&gt;  <span class="string" style="color:rgb(138, 190, 183)">&#39;greengarden&#39;</span>,
    <span class="string" style="color:rgb(138, 190, 183)">&#39;dbdriver&#39;</span>      =&gt;  <span class="string" style="color:rgb(138, 190, 183)">&#39;mysql&#39;</span>,
    <span class="string" style="color:rgb(138, 190, 183)">&#39;dbprefix&#39;</span>      =&gt;  <span class="string" style="color:rgb(138, 190, 183)">&#39;default_&#39;</span>,
    <span class="string" style="color:rgb(138, 190, 183)">&#39;active_r&#39;</span>      =&gt;  <span class="keyword" style="color:rgb(204, 153, 204)">TRUE</span>,
    <span class="string" style="color:rgb(138, 190, 183)">&#39;pconnect&#39;</span>      =&gt;  <span class="keyword" style="color:rgb(204, 153, 204)">TRUE</span>,
    <span class="string" style="color:rgb(138, 190, 183)">&#39;db_debug&#39;</span>      =&gt;  <span class="keyword" style="color:rgb(204, 153, 204)">TRUE</span>,
    <span class="string" style="color:rgb(138, 190, 183)">&#39;cache_on&#39;</span>      =&gt;  <span class="keyword" style="color:rgb(204, 153, 204)">FALSE</span>,
    <span class="string" style="color:rgb(138, 190, 183)">&#39;char_set&#39;</span>      =&gt;  <span class="string" style="color:rgb(138, 190, 183)">&#39;utf8&#39;</span>,
    <span class="string" style="color:rgb(138, 190, 183)">&#39;dbcollat&#39;</span>      =&gt;  <span class="string" style="color:rgb(138, 190, 183)">&#39;utf8_unicode_ci&#39;</span>,
    <span class="string" style="color:rgb(138, 190, 183)">&#39;port&#39;</span>          =&gt;  <span class="number" style="color:rgb(249, 145, 87)">3306</span>,

    <em class="comment" style="color:rgb(150, 152, 150); font-style:italic">// &#39;Tough love&#39;: Forces strict mode to test your app for best compatibility</em>
    <span class="string" style="color:rgb(138, 190, 183)">&#39;stricton&#39;</span>      =&gt; <span class="keyword" style="color:rgb(204, 153, 204)">TRUE</span>,
 );
</code>
</pre>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59);">Each of these corresponds to a database group in your database.php configuration file.<br />
<br />
<span style="background-color:rgb(255, 255, 255); font-family:arial,liberation sans,dejavu sans,sans-serif; font-size:14px; line-height:18px">The documentation for connecting to multiple databases can be found</span>&nbsp;-&nbsp;<a href="http://ellislab.com/codeigniter/user-guide/database/connecting.html" rel="external" style="font-family: Helvetica, Arial, sans-serif; font-size: 16px; line-height: 22px;">Here</a></p>

<h3 id="checking-the-environment-in-layouts" style="font-size: 16px; margin-top: 1em; margin-bottom: 1em; color: rgb(84, 84, 84);">Checking the Environment In Layouts</h3>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59);">If you&#39;d like to conditionally check the environment in your GreenGarden layout, you can do so with the&nbsp;<strong>global:environment</strong>&nbsp;tag:</p>

<pre style="font-family: monospace, serif; font-size: 1em; white-space: pre-wrap; word-wrap: break-word;">


<code class="php" style="font-family: monospace, serif; font-size: 11px; text-shadow: none; display: block; padding: 1em; background-color: rgb(71, 73, 73); color: rgb(209, 217, 225); border-top-left-radius: 3px; border-top-right-radius: 3px; border-bottom-right-radius: 3px; border-bottom-left-radius: 3px; background-position: initial initial; background-repeat: initial initial;">{{ <span class="keyword" style="color:rgb(204, 153, 204)">if</span> <span class="keyword" style="color:rgb(204, 153, 204)">global</span>:environment == <span class="string" style="color:rgb(138, 190, 183)">&#39;production&#39;</span> }}
    <em class="comment" style="color:rgb(150, 152, 150); font-style:italic">// Production-only content</em>
{{ <span class="keyword" style="color:rgb(204, 153, 204)">endif</span> }}</code>
</pre>
</div>
