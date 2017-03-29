<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">GreenGarden is built to be modular, so creating modules is a pretty simple process. The core modules are stored in&nbsp;<dfn style="background-color: rgb(232, 232, 232); text-shadow: none; padding: 2px 4px;">system/greengarden/modules</dfn>&nbsp;and any module that are created should go into &nbsp;<dfn style="background-color: rgb(232, 232, 232); text-shadow: none; padding: 2px 4px;">system/greengarden/modules</dfn>.</p>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">Each module can contain the following directories:</p>

<ul style="margin-top: 1em; margin-bottom: 1em; padding-top: 0px; padding-right: 0px; padding-bottom: 0px; color: rgb(34, 34, 34); font-family: Helvetica, Arial, sans-serif; font-size: 16px; line-height: 22px;">
	<li style="font-size: 13px; color: rgb(59, 59, 59);">config/</li>
	<li style="font-size: 13px; color: rgb(59, 59, 59);">controllers/</li>
	<li style="font-size: 13px; color: rgb(59, 59, 59);">helpers/</li>
	<li style="font-size: 13px; color: rgb(59, 59, 59);">libraries/</li>
	<li style="font-size: 13px; color: rgb(59, 59, 59);">models/</li>
	<li style="font-size: 13px; color: rgb(59, 59, 59);">views/</li>
	<li style="font-size: 13px; color: rgb(59, 59, 59);">js/</li>
	<li style="font-size: 13px; color: rgb(59, 59, 59);">css/</li>
	<li style="font-size: 13px; color: rgb(59, 59, 59);">img/</li>
</ul>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">If a module will need to have a front-end (something that displays to the user) then it should contain at least one controller, and that controller should be named after the module.</p>

<pre style="font-family: monospace, serif; font-size: 16px; white-space: pre-wrap; word-wrap: break-word; color: rgb(34, 34, 34); line-height: 22px;">


<code class="javascript" style="font-family: monospace, serif; font-size: 11px; text-shadow: none; display: block; padding: 1em; background-color: rgb(71, 73, 73); color: rgb(209, 217, 225); border-top-left-radius: 3px; border-top-right-radius: 3px; border-bottom-right-radius: 3px; border-bottom-left-radius: 3px; background-position: initial initial; background-repeat: initial initial;"><span class="xml">system/greengarden/modules/media/controllers/media.php
</span></code>
</pre>

<h2 id="the-module-details_php-file" style="font-size: 18px; margin-top: 0.83em; margin-bottom: 0.83em; color: rgb(59, 59, 59); border-bottom-width: 1px; border-bottom-style: solid; border-bottom-color: rgb(228, 234, 240); font-family: Helvetica, Arial, sans-serif;">The Module details.php File</h2>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">Each module contains a&nbsp;<dfn style="background-color: rgb(232, 232, 232); text-shadow: none; padding: 2px 4px;">details.php</dfn>&nbsp;file which contains its name, description, version, whether it is available in the backend and/or frontend, admin menus, etc. If you set a module to&nbsp;<code style="font-family: monospace, serif; font-size: 11px; text-shadow: none;">backend =&gt; false</code>then it will not show in the admin panel menu. Likewise if you set it to&nbsp;<code style="font-family: monospace, serif; font-size: 11px; text-shadow: none;">frontend =&gt; false</code>&nbsp;it will not be available in places like Navigation where it shows a list of modules to link to.</p>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">You must use&nbsp;<code style="font-family: monospace, serif; font-size: 11px; text-shadow: none;">$this-&gt;db-&gt;dbprefix(&#39;table_name&#39;)</code>&nbsp;when running manual queries. This makes sure the module is using the correct database table as all table names are prefixed with a &quot;site ref&quot; which in most installations will simply be &quot;default_&quot;.&nbsp;</p>

<div class="tip" style="font-size: 13px; color: rgb(59, 59, 59); font-style: italic; margin-bottom: 15px; font-family: Helvetica, Arial, sans-serif;"><strong>Note:</strong>&nbsp;this is only necessary when using&nbsp;<code style="font-family: monospace, serif; font-size: 11px; text-shadow: none;">$this-&gt;db-&gt;query()</code>&nbsp;or similar. Active Record such as<code style="font-family: monospace, serif; font-size: 11px; text-shadow: none;">$this-&gt;db-&gt;where()</code>&nbsp;and&nbsp;<code style="font-family: monospace, serif; font-size: 11px; text-shadow: none;">$this-&gt;db-&gt;get()</code>&nbsp;add the prefix automatically. You can also manage your tables with dbforge to avoid this step as it automatically adds the prefix.</div>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">If you wish to create a module that is available for use across all sites on a Multi-Site install then you can specify your own prefix before running queries to that table. Just remember to set it back in case GreenGarden makes more queries after your module. You may set the prefix using&nbsp;<code style="font-family: monospace, serif; font-size: 11px; text-shadow: none;">$this-&gt;db-&gt;set_dbprefix(&#39;custom&#39;);</code>&nbsp;and you may set it back by using&nbsp;<code style="font-family: monospace, serif; font-size: 11px; text-shadow: none;">$this-&gt;db-&gt;set_dbprefix(SITE_REF.&#39;_&#39;);</code></p>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">Here is the basic structure for the details.php file:</p>

<pre style="font-family: monospace, serif; font-size: 16px; white-space: pre-wrap; word-wrap: break-word; color: rgb(34, 34, 34); line-height: 22px;">


<code class="php" style="font-family: monospace, serif; font-size: 11px; text-shadow: none; display: block; padding: 1em; background-color: rgb(71, 73, 73); color: rgb(209, 217, 225); border-top-left-radius: 3px; border-top-right-radius: 3px; border-bottom-right-radius: 3px; border-bottom-left-radius: 3px; background-position: initial initial; background-repeat: initial initial;"><span class="preprocessor" style="color:rgb(249, 145, 87)">&lt;?php</span> defined(<span class="string" style="color:rgb(138, 190, 183)">&#39;BASEPATH&#39;</span>) <span class="keyword" style="color:rgb(204, 153, 204)">or</span> <span class="keyword" style="color:rgb(204, 153, 204)">exit</span>(<span class="string" style="color:rgb(138, 190, 183)">&#39;No direct script access allowed&#39;</span>);

<span class="class"><span class="keyword" style="color:rgb(242, 119, 122)">class</span> <span class="title" style="color:rgb(255, 204, 102)">Module_Sample</span> <span class="keyword" style="color:rgb(242, 119, 122)">extends</span> <span class="title" style="color:rgb(255, 204, 102)">Module</span> {</span>

    <span class="keyword" style="color:rgb(204, 153, 204)">public</span> <span class="variable" style="color:rgb(255, 204, 102)">$version</span> = <span class="string" style="color:rgb(138, 190, 183)">&#39;2.0&#39;</span>;

    <span class="keyword" style="color:rgb(204, 153, 204)">public</span> <span class="function"><span class="keyword" style="color:rgb(204, 153, 204)">function</span> <span class="title" style="color:rgb(181, 189, 104)">info</span><span class="params">()</span>
    {</span>
        <span class="keyword" style="color:rgb(204, 153, 204)">return</span> <span class="keyword" style="color:rgb(204, 153, 204)">array</span>(
            <span class="string" style="color:rgb(138, 190, 183)">&#39;name&#39;</span> =&gt; <span class="keyword" style="color:rgb(204, 153, 204)">array</span>(
                <span class="string" style="color:rgb(138, 190, 183)">&#39;en&#39;</span> =&gt; <span class="string" style="color:rgb(138, 190, 183)">&#39;Sample&#39;</span>
            ),
            <span class="string" style="color:rgb(138, 190, 183)">&#39;description&#39;</span> =&gt; <span class="keyword" style="color:rgb(204, 153, 204)">array</span>(
                <span class="string" style="color:rgb(138, 190, 183)">&#39;en&#39;</span> =&gt; <span class="string" style="color:rgb(138, 190, 183)">&#39;This is a GreenGarden module sample.&#39;</span>
            ),
            <span class="string" style="color:rgb(138, 190, 183)">&#39;frontend&#39;</span> =&gt; <span class="keyword" style="color:rgb(204, 153, 204)">true</span>,
            <span class="string" style="color:rgb(138, 190, 183)">&#39;backend&#39;</span> =&gt; <span class="keyword" style="color:rgb(204, 153, 204)">true</span>,
            <span class="string" style="color:rgb(138, 190, 183)">&#39;menu&#39;</span> =&gt; <span class="string" style="color:rgb(138, 190, 183)">&#39;content&#39;</span>, <em class="comment" style="color:rgb(150, 152, 150); font-style:italic">// You can also place modules in their top level menu. For example try: &#39;menu&#39; =&gt; &#39;Sample&#39;,</em>
            <span class="string" style="color:rgb(138, 190, 183)">&#39;sections&#39;</span> =&gt; <span class="keyword" style="color:rgb(204, 153, 204)">array</span>(
                <span class="string" style="color:rgb(138, 190, 183)">&#39;items&#39;</span> =&gt; <span class="keyword" style="color:rgb(204, 153, 204)">array</span>( <em class="comment" style="color:rgb(150, 152, 150); font-style:italic">//&quot;items&quot; will be the same in the Admin controller as protected $section filed</em>
                    <span class="string" style="color:rgb(138, 190, 183)">&#39;name&#39;</span>  =&gt; <span class="string" style="color:rgb(138, 190, 183)">&#39;sample:items&#39;</span>, <em class="comment" style="color:rgb(150, 152, 150); font-style:italic">// These are translated from your language file</em>
                    <span class="string" style="color:rgb(138, 190, 183)">&#39;uri&#39;</span>   =&gt; <span class="string" style="color:rgb(138, 190, 183)">&#39;admin/sample&#39;</span>,
                        <span class="string" style="color:rgb(138, 190, 183)">&#39;shortcuts&#39;</span> =&gt; <span class="keyword" style="color:rgb(204, 153, 204)">array</span>(
                            <span class="string" style="color:rgb(138, 190, 183)">&#39;create&#39;</span> =&gt; <span class="keyword" style="color:rgb(204, 153, 204)">array</span>(
                                <span class="string" style="color:rgb(138, 190, 183)">&#39;name&#39;</span>  =&gt; <span class="string" style="color:rgb(138, 190, 183)">&#39;sample:create&#39;</span>,
                                <span class="string" style="color:rgb(138, 190, 183)">&#39;uri&#39;</span>   =&gt; <span class="string" style="color:rgb(138, 190, 183)">&#39;admin/sample/create&#39;</span>,
                                <span class="string" style="color:rgb(138, 190, 183)">&#39;class&#39;</span> =&gt; <span class="string" style="color:rgb(138, 190, 183)">&#39;add&#39;</span>
                                )
                            )
                        )
                )
        );
    }
}
</code>
</pre>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">You can supply as many extra languages as you like, by default the en version of name and description will be used.</p>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">This array will be available in your Public_Controller&#39;s and Admin_Controller&#39;s via&nbsp;<code style="font-family: monospace, serif; font-size: 11px; text-shadow: none;">$this-&gt;module_details[&#39;name&#39;]</code>. Notice, name and description will use the active language, not return the whole array.</p>

<h2 id="public-controllers" style="font-size: 18px; margin-top: 0.83em; margin-bottom: 0.83em; color: rgb(59, 59, 59); border-bottom-width: 1px; border-bottom-style: solid; border-bottom-color: rgb(228, 234, 240); font-family: Helvetica, Arial, sans-serif;">Public Controllers</h2>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">In a normal CodeIgniter installation there is only one controller class. In GreenGarden there are four. Controller, My_Controller, Admin_Controller and Public_Controller. To use one of these you can extend them like so:</p>

<pre style="font-family: monospace, serif; font-size: 16px; white-space: pre-wrap; word-wrap: break-word; color: rgb(34, 34, 34); line-height: 22px;">


<code class="php" style="font-family: monospace, serif; font-size: 11px; text-shadow: none; display: block; padding: 1em; background-color: rgb(71, 73, 73); color: rgb(209, 217, 225); border-top-left-radius: 3px; border-top-right-radius: 3px; border-bottom-right-radius: 3px; border-bottom-left-radius: 3px; background-position: initial initial; background-repeat: initial initial;"><span class="class"><span class="keyword" style="color:rgb(242, 119, 122)">class</span> <span class="title" style="color:rgb(255, 204, 102)">News</span> <span class="keyword" style="color:rgb(242, 119, 122)">extends</span> <span class="title" style="color:rgb(255, 204, 102)">Public_Controller</span> {</span>

    <span class="function"><span class="keyword" style="color:rgb(204, 153, 204)">function</span> <span class="title" style="color:rgb(181, 189, 104)">index</span><span class="params">()</span>
    {</span>
        <span class="variable" style="color:rgb(255, 204, 102)">$message</span> = <span class="string" style="color:rgb(138, 190, 183)">&quot;Hello World!&quot;</span>;

        <em class="comment" style="color:rgb(150, 152, 150); font-style:italic">// Loads from addons/&lt;site-ref&gt;/modules/blog/views/view_name.php</em>
        <span class="variable" style="color:rgb(255, 204, 102)">$this</span>-&gt;template
                -&gt;set(<span class="string" style="color:rgb(138, 190, 183)">&#39;message&#39;</span> , <span class="variable" style="color:rgb(255, 204, 102)">$message</span>)
                -&gt;build(<span class="string" style="color:rgb(138, 190, 183)">&#39;view_name&#39;</span>);
     }
}
</code>
</pre>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">This page will be available to anyone whether logged in or not and will use the frontend design. That means it will use the current active theme and show any login data and navigation, etc and can be viewed via &quot;<a href="http://example.com/modulename&quot;" rel="external">http://example.com/modulename&quot;</a>;.</p>

<h2 id="admin-controllers" style="font-size: 18px; margin-top: 0.83em; margin-bottom: 0.83em; color: rgb(59, 59, 59); border-bottom-width: 1px; border-bottom-style: solid; border-bottom-color: rgb(228, 234, 240); font-family: Helvetica, Arial, sans-serif;">Admin Controllers</h2>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">Admin controllers have a few different properties to them. It will automatically check that a user has permission to be there, and redirect them to a login page if not. This means they either need to have a user role of &quot;admin&quot; or be allowed specific permission to access the module.</p>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;"><dfn style="background-color: rgb(232, 232, 232); text-shadow: none; padding: 2px 4px;">system/greengarden/modules/<strong>&lt;module-name&gt;</strong>/controllers/admin.php</dfn></p>

<pre style="font-family: monospace, serif; font-size: 16px; white-space: pre-wrap; word-wrap: break-word; color: rgb(34, 34, 34); line-height: 22px;">


<code class="php" style="font-family: monospace, serif; font-size: 11px; text-shadow: none; display: block; padding: 1em; background-color: rgb(71, 73, 73); color: rgb(209, 217, 225); border-top-left-radius: 3px; border-top-right-radius: 3px; border-bottom-right-radius: 3px; border-bottom-left-radius: 3px; background-position: initial initial; background-repeat: initial initial;"><span class="class"><span class="keyword" style="color:rgb(242, 119, 122)">class</span> <span class="title" style="color:rgb(255, 204, 102)">Admin</span> <span class="keyword" style="color:rgb(242, 119, 122)">extends</span> <span class="title" style="color:rgb(255, 204, 102)">Admin_Controller</span> {</span>

    <span class="keyword" style="color:rgb(204, 153, 204)">protected</span> <span class="variable" style="color:rgb(255, 204, 102)">$section</span> = <span class="string" style="color:rgb(138, 190, 183)">&quot;item&quot;</span>; <em class="comment" style="color:rgb(150, 152, 150); font-style:italic">//This must match the name in the &#39;sections&#39; field in details.php</em>

    <span class="function"><span class="keyword" style="color:rgb(204, 153, 204)">function</span> <span class="title" style="color:rgb(181, 189, 104)">index</span><span class="params">()</span>
    {</span>
        <span class="variable" style="color:rgb(255, 204, 102)">$message</span> = <span class="string" style="color:rgb(138, 190, 183)">&quot;Hello logged in admin guy!&quot;</span>;

        <em class="comment" style="color:rgb(150, 152, 150); font-style:italic">// Loads from addons/modules/blog/views/admin/view_name.php</em>
        <span class="variable" style="color:rgb(255, 204, 102)">$this</span>-&gt;template
                -&gt;set(<span class="string" style="color:rgb(138, 190, 183)">&#39;message&#39;</span> , <span class="variable" style="color:rgb(255, 204, 102)">$message</span>)
                -&gt;build(<span class="string" style="color:rgb(138, 190, 183)">&#39;admin/view_name&#39;</span>);
     }
}</code>
</pre>

<h2 id="other" style="font-size: 18px; margin-top: 0.83em; margin-bottom: 0.83em; color: rgb(59, 59, 59); border-bottom-width: 1px; border-bottom-style: solid; border-bottom-color: rgb(228, 234, 240); font-family: Helvetica, Arial, sans-serif;">Other</h2>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">Language files are not automatically loaded so if you want to make use of them, make sure that you are loading them in your controllers.</p>

<pre style="font-family: monospace, serif; font-size: 16px; white-space: pre-wrap; word-wrap: break-word; color: rgb(34, 34, 34); line-height: 22px;">


<code class="sql" style="font-family: monospace, serif; font-size: 11px; text-shadow: none; display: block; padding: 1em; background-color: rgb(71, 73, 73); color: rgb(209, 217, 225); border-top-left-radius: 3px; border-top-right-radius: 3px; border-bottom-right-radius: 3px; border-bottom-left-radius: 3px; background-position: initial initial; background-repeat: initial initial;">$this-&gt;lang-&gt;<span class="operator"><span class="keyword" style="color:rgb(204, 153, 204)">load</span>(<span class="string" style="color:rgb(138, 190, 183)">&#39;MODULENAME&#39;</span>);</span>
</code>
</pre>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">The config folder is where you can place your config files should they be needed. They follow the CodeIgniter setup. you can find more information&nbsp;<a href="http://ellislab.com/codeigniter/user-guide/libraries/config.html" style="color: rgb(80, 136, 251); text-decoration: none;" target="blank">here</a>.</p>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">If you need to have more than one admin controller you will need to setup a routes.php which will reside in your config file. For instance:</p>

<pre style="font-family: monospace, serif; font-size: 16px; white-space: pre-wrap; word-wrap: break-word; color: rgb(34, 34, 34); line-height: 22px;">


<code class="php" style="font-family: monospace, serif; font-size: 11px; text-shadow: none; display: block; padding: 1em; background-color: rgb(71, 73, 73); color: rgb(209, 217, 225); border-top-left-radius: 3px; border-top-right-radius: 3px; border-bottom-right-radius: 3px; border-bottom-left-radius: 3px; background-position: initial initial; background-repeat: initial initial;"><span class="preprocessor" style="color:rgb(249, 145, 87)">&lt;?php</span>  defined(<span class="string" style="color:rgb(138, 190, 183)">&#39;BASEPATH&#39;</span>) <span class="keyword" style="color:rgb(204, 153, 204)">or</span> <span class="keyword" style="color:rgb(204, 153, 204)">exit</span>(<span class="string" style="color:rgb(138, 190, 183)">&#39;No direct script access allowed&#39;</span>);

<em class="comment" style="color:rgb(150, 152, 150); font-style:italic">// admin</em>
<span class="variable" style="color:rgb(255, 204, 102)">$route</span>[<span class="string" style="color:rgb(138, 190, 183)">&#39;mymodule/admin/media(/:any)?&#39;</span>]       = <span class="string" style="color:rgb(138, 190, 183)">&#39;admin$1&#39;</span>;
<span class="variable" style="color:rgb(255, 204, 102)">$route</span>[<span class="string" style="color:rgb(138, 190, 183)">&#39;mymodule/admin/search(/:any)?&#39;</span>]     = <span class="string" style="color:rgb(138, 190, 183)">&#39;search$1&#39;</span>;
</code>
</pre>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">This would mean you would have the following files in your module:</p>

<pre style="font-family: monospace, serif; font-size: 16px; white-space: pre-wrap; word-wrap: break-word; color: rgb(34, 34, 34); line-height: 22px;">


<code class="undefined" style="font-family: monospace, serif; font-size: 11px; text-shadow: none; display: block; padding: 1em; background-color: rgb(71, 73, 73); color: rgb(209, 217, 225); border-top-left-radius: 3px; border-top-right-radius: 3px; border-bottom-right-radius: 3px; border-bottom-left-radius: 3px; background-position: initial initial; background-repeat: initial initial;">controllers/admin.php
controllers/search.php
</code>
</pre>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">More information on routes can be found&nbsp;<a href="http://ellislab.com/codeigniter/user-guide/general/routing.html" style="color: rgb(80, 136, 251); text-decoration: none;" target="blank">here</a>.</p>
