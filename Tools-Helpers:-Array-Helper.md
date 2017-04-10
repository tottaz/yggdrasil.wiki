This helper adds functionality not available in the&nbsp;</span><a href="http://codeigniter.com/user_guide/helpers/array_helper.html">CodeIgniter Array Helper</a>

<h2 id="functions" style="font-size: 18px; margin-top: 0.83em; margin-bottom: 0.83em; color: rgb(59, 59, 59); border-bottom-width: 1px; border-bottom-style: solid; border-bottom-color: rgb(228, 234, 240); font-family: Helvetica, Arial, sans-serif;">Functions</h2>

<h3 id="array_object_merge(&amp;object,array)" style="font-size: 16px; margin-top: 1em; margin-bottom: 1em; color: rgb(84, 84, 84); font-family: Helvetica, Arial, sans-serif; line-height: 22px;">array_object_merge(&amp;$object, $array)</h3>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">Merge an array or an object into another object. Returns the merged object.</p>

<table cellpadding="0" cellspacing="0" style="border-spacing: 0px; font-size: 12px; width: 590px; color: rgb(34, 34, 34); font-family: Helvetica, Arial, sans-serif;">
	<tbody>
		<tr>
			<th style="background-color: rgb(102, 102, 102); color: rgb(255, 255, 255); text-shadow: none;" width="100">Name</th>
			<th style="background-color: rgb(102, 102, 102); color: rgb(255, 255, 255); text-shadow: none;" width="100">Default</th>
			<th style="background-color: rgb(102, 102, 102); color: rgb(255, 255, 255); text-shadow: none;" width="100">Required</th>
			<th style="background-color: rgb(102, 102, 102); color: rgb(255, 255, 255); text-shadow: none;">Description</th>
		</tr>
		<tr>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">object</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">&nbsp;</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">Yes</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">The Object to merge into. Passed by reference.</td>
		</tr>
		<tr>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">array</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">&nbsp;</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">Yes</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">The Array or Object to merge</td>
		</tr>
	</tbody>
</table>

<h3 id="array_for_select(args)" style="font-size: 16px; margin-top: 1em; margin-bottom: 1em; color: rgb(84, 84, 84); font-family: Helvetica, Arial, sans-serif; line-height: 22px;">array_for_select(args)</h3>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">Reformat an array to be ready for the HTML Select helper or other shenanigans.</p>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">This function can behave in different ways based on how you pass in your arguments. Please refer to one of the following formats:</p>

<h4 id="array_for_select(array,keys_key,values_key)" style="font-size: 13px; margin-top: 1.33em; margin-bottom: 1.33em; color: rgb(75, 75, 75); font-family: Helvetica, Arial, sans-serif;">array_for_select($array, $keys_key, $values_key)</h4>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">This is the most common usage and will reformat your array so that the&nbsp;<var style="background-color: rgb(236, 245, 215); text-shadow: none; padding: 2px 4px; font-family: monospace, serif; font-style: normal; color: rgb(119, 130, 91); background-position: initial initial; background-repeat: initial initial;">$keys_key</var>&nbsp;will be the new array keys and the&nbsp;<var style="background-color: rgb(236, 245, 215); text-shadow: none; padding: 2px 4px; font-family: monospace, serif; font-style: normal; color: rgb(119, 130, 91); background-position: initial initial; background-repeat: initial initial;">$values_key</var>&nbsp;will be the new values. See code example below.</p>

<table cellpadding="0" cellspacing="0" style="border-spacing: 0px; font-size: 12px; width: 590px; color: rgb(34, 34, 34); font-family: Helvetica, Arial, sans-serif;">
	<tbody>
		<tr>
			<th style="background-color: rgb(102, 102, 102); color: rgb(255, 255, 255); text-shadow: none;" width="100">Name</th>
			<th style="background-color: rgb(102, 102, 102); color: rgb(255, 255, 255); text-shadow: none;" width="100">Default</th>
			<th style="background-color: rgb(102, 102, 102); color: rgb(255, 255, 255); text-shadow: none;" width="100">Required</th>
			<th style="background-color: rgb(102, 102, 102); color: rgb(255, 255, 255); text-shadow: none;">Description</th>
		</tr>
		<tr>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">array</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">&nbsp;</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">Yes</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">The Array of data. See format below.</td>
		</tr>
		<tr>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">keys_key</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">&nbsp;</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">Yes</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">The&nbsp;<em>key</em>&nbsp;to the new keys value</td>
		</tr>
		<tr>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">values_key</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">&nbsp;</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">Yes</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">The&nbsp;<em>key</em>&nbsp;to the new values value</td>
		</tr>
	</tbody>
</table>

<pre style="font-family: monospace, serif; font-size: 16px; white-space: pre-wrap; word-wrap: break-word; color: rgb(34, 34, 34); line-height: 22px;">


<code class="php" style="font-family: monospace, serif; font-size: 11px; text-shadow: none; display: block; padding: 1em; background-color: rgb(71, 73, 73); color: rgb(209, 217, 225); border-top-left-radius: 3px; border-top-right-radius: 3px; border-bottom-right-radius: 3px; border-bottom-left-radius: 3px; background-position: initial initial; background-repeat: initial initial;"><span class="comment" style="color: rgb(150, 152, 150); font-style: italic;">// input array</span>
<span class="variable" style="color: rgb(255, 204, 102);">$array</span> = <span class="keyword" style="color: rgb(204, 153, 204);">array</span>(
    <span class="keyword" style="color: rgb(204, 153, 204);">array</span>(<span class="string" style="color: rgb(138, 190, 183);">&#39;id&#39;</span> =&gt; <span class="number" style="color: rgb(249, 145, 87);">1</span>, <span class="string" style="color: rgb(138, 190, 183);">&#39;title&#39;</span> =&gt; <span class="string" style="color: rgb(138, 190, 183);">&#39;One&#39;</span>),
    <span class="keyword" style="color: rgb(204, 153, 204);">array</span>(<span class="string" style="color: rgb(138, 190, 183);">&#39;id&#39;</span> =&gt; <span class="number" style="color: rgb(249, 145, 87);">2</span>, <span class="string" style="color: rgb(138, 190, 183);">&#39;title&#39;</span> =&gt; <span class="string" style="color: rgb(138, 190, 183);">&#39;Two&#39;</span>),
    <span class="keyword" style="color: rgb(204, 153, 204);">array</span>(<span class="string" style="color: rgb(138, 190, 183);">&#39;id&#39;</span> =&gt; <span class="number" style="color: rgb(249, 145, 87);">3</span>, <span class="string" style="color: rgb(138, 190, 183);">&#39;title&#39;</span> =&gt; <span class="string" style="color: rgb(138, 190, 183);">&#39;Three&#39;</span>)
);

<span class="comment" style="color: rgb(150, 152, 150); font-style: italic;">// usage</span>
<span class="variable" style="color: rgb(255, 204, 102);">$result</span> = array_for_select(<span class="variable" style="color: rgb(255, 204, 102);">$array</span>, <span class="string" style="color: rgb(138, 190, 183);">&#39;id&#39;</span>, <span class="string" style="color: rgb(138, 190, 183);">&#39;title&#39;</span>);

<span class="comment" style="color: rgb(150, 152, 150); font-style: italic;">// $result</span>
<span class="keyword" style="color: rgb(204, 153, 204);">Array</span>
(
    [<span class="number" style="color: rgb(249, 145, 87);">1</span>] =&gt; One
    [<span class="number" style="color: rgb(249, 145, 87);">2</span>] =&gt; Two
    [<span class="number" style="color: rgb(249, 145, 87);">3</span>] =&gt; Three
);
</code>
</pre>

<h4 id="array_for_select(array,values_key)" style="font-size: 13px; margin-top: 1.33em; margin-bottom: 1.33em; color: rgb(75, 75, 75); font-family: Helvetica, Arial, sans-serif;">array_for_select($array, $values_key)</h4>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">This is used when you have key / value pairs and want to preserve the keys. This will reformat your array so that the&nbsp;<var style="background-color: rgb(236, 245, 215); text-shadow: none; padding: 2px 4px; font-family: monospace, serif; font-style: normal; color: rgb(119, 130, 91); background-position: initial initial; background-repeat: initial initial;">$array</var>&#39;s key will be the new array keys and the&nbsp;<var style="background-color: rgb(236, 245, 215); text-shadow: none; padding: 2px 4px; font-family: monospace, serif; font-style: normal; color: rgb(119, 130, 91); background-position: initial initial; background-repeat: initial initial;">$values_key</var>&nbsp;will be the new values. See code example below.</p>

<table cellpadding="0" cellspacing="0" style="border-spacing: 0px; font-size: 12px; width: 590px; color: rgb(34, 34, 34); font-family: Helvetica, Arial, sans-serif;">
	<tbody>
		<tr>
			<th style="background-color: rgb(102, 102, 102); color: rgb(255, 255, 255); text-shadow: none;" width="100">Name</th>
			<th style="background-color: rgb(102, 102, 102); color: rgb(255, 255, 255); text-shadow: none;" width="100">Default</th>
			<th style="background-color: rgb(102, 102, 102); color: rgb(255, 255, 255); text-shadow: none;" width="100">Required</th>
			<th style="background-color: rgb(102, 102, 102); color: rgb(255, 255, 255); text-shadow: none;">Description</th>
		</tr>
		<tr>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">array</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">&nbsp;</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">Yes</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">The Array of data. See format below.</td>
		</tr>
		<tr>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">values_key</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">&nbsp;</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">Yes</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">The&nbsp;<em>key</em>&nbsp;to the new values value</td>
		</tr>
	</tbody>
</table>

<pre style="font-family: monospace, serif; font-size: 16px; white-space: pre-wrap; word-wrap: break-word; color: rgb(34, 34, 34); line-height: 22px;">


<code class="php" style="font-family: monospace, serif; font-size: 11px; text-shadow: none; display: block; padding: 1em; background-color: rgb(71, 73, 73); color: rgb(209, 217, 225); border-top-left-radius: 3px; border-top-right-radius: 3px; border-bottom-right-radius: 3px; border-bottom-left-radius: 3px; background-position: initial initial; background-repeat: initial initial;"><span class="comment" style="color: rgb(150, 152, 150); font-style: italic;">// input array</span>
<span class="variable" style="color: rgb(255, 204, 102);">$array</span> = <span class="keyword" style="color: rgb(204, 153, 204);">array</span>(
    <span class="string" style="color: rgb(138, 190, 183);">&#39;item_1&#39;</span> =&gt; <span class="keyword" style="color: rgb(204, 153, 204);">array</span>(<span class="string" style="color: rgb(138, 190, 183);">&#39;id&#39;</span> =&gt; <span class="number" style="color: rgb(249, 145, 87);">1</span>, <span class="string" style="color: rgb(138, 190, 183);">&#39;title&#39;</span> =&gt; <span class="string" style="color: rgb(138, 190, 183);">&#39;One&#39;</span>),
    <span class="string" style="color: rgb(138, 190, 183);">&#39;item_2&#39;</span> =&gt; <span class="keyword" style="color: rgb(204, 153, 204);">array</span>(<span class="string" style="color: rgb(138, 190, 183);">&#39;id&#39;</span> =&gt; <span class="number" style="color: rgb(249, 145, 87);">2</span>, <span class="string" style="color: rgb(138, 190, 183);">&#39;title&#39;</span> =&gt; <span class="string" style="color: rgb(138, 190, 183);">&#39;Two&#39;</span>),
    <span class="string" style="color: rgb(138, 190, 183);">&#39;item_3&#39;</span> =&gt; <span class="keyword" style="color: rgb(204, 153, 204);">array</span>(<span class="string" style="color: rgb(138, 190, 183);">&#39;id&#39;</span> =&gt; <span class="number" style="color: rgb(249, 145, 87);">3</span>, <span class="string" style="color: rgb(138, 190, 183);">&#39;title&#39;</span> =&gt; <span class="string" style="color: rgb(138, 190, 183);">&#39;Three&#39;</span>)
);

<span class="comment" style="color: rgb(150, 152, 150); font-style: italic;">// usage</span>
<span class="variable" style="color: rgb(255, 204, 102);">$result</span> = array_for_select(<span class="variable" style="color: rgb(255, 204, 102);">$array</span>, <span class="string" style="color: rgb(138, 190, 183);">&#39;title&#39;</span>);

<span class="comment" style="color: rgb(150, 152, 150); font-style: italic;">// $result</span>
<span class="keyword" style="color: rgb(204, 153, 204);">Array</span>
(
    [item_1] =&gt; One
    [item_2] =&gt; Two
    [item_3] =&gt; Three
);
</code>
</pre>

<h4 id="array_for_select(array)" style="font-size: 13px; margin-top: 1.33em; margin-bottom: 1.33em; color: rgb(75, 75, 75); font-family: Helvetica, Arial, sans-serif;">array_for_select($array)</h4>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">This is used when you have a collection of values that need the same keys and values. This will reformat your array so that the&nbsp;<var style="background-color: rgb(236, 245, 215); text-shadow: none; padding: 2px 4px; font-family: monospace, serif; font-style: normal; color: rgb(119, 130, 91); background-position: initial initial; background-repeat: initial initial;">$array</var>&#39;s key will be the new array key and value. See code example below.</p>

<table cellpadding="0" cellspacing="0" style="border-spacing: 0px; font-size: 12px; width: 590px; color: rgb(34, 34, 34); font-family: Helvetica, Arial, sans-serif;">
	<tbody>
		<tr>
			<th style="background-color: rgb(102, 102, 102); color: rgb(255, 255, 255); text-shadow: none;" width="100">Name</th>
			<th style="background-color: rgb(102, 102, 102); color: rgb(255, 255, 255); text-shadow: none;" width="100">Default</th>
			<th style="background-color: rgb(102, 102, 102); color: rgb(255, 255, 255); text-shadow: none;" width="100">Required</th>
			<th style="background-color: rgb(102, 102, 102); color: rgb(255, 255, 255); text-shadow: none;">Description</th>
		</tr>
		<tr>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">array</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">&nbsp;</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">Yes</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">The Array of data. See format below.</td>
		</tr>
	</tbody>
</table>

<pre style="font-family: monospace, serif; font-size: 16px; white-space: pre-wrap; word-wrap: break-word; color: rgb(34, 34, 34); line-height: 22px;">


<code class="php" style="font-family: monospace, serif; font-size: 11px; text-shadow: none; display: block; padding: 1em; background-color: rgb(71, 73, 73); color: rgb(209, 217, 225); border-top-left-radius: 3px; border-top-right-radius: 3px; border-bottom-right-radius: 3px; border-bottom-left-radius: 3px; background-position: initial initial; background-repeat: initial initial;"><span class="comment" style="color: rgb(150, 152, 150); font-style: italic;">// input array</span>
<span class="variable" style="color: rgb(255, 204, 102);">$array</span> = <span class="keyword" style="color: rgb(204, 153, 204);">array</span>(
    <span class="string" style="color: rgb(138, 190, 183);">&#39;One&#39;</span>,
    <span class="string" style="color: rgb(138, 190, 183);">&#39;Two&#39;</span>,
    <span class="string" style="color: rgb(138, 190, 183);">&#39;Three&#39;</span>
);

<span class="comment" style="color: rgb(150, 152, 150); font-style: italic;">// usage</span>
<span class="variable" style="color: rgb(255, 204, 102);">$result</span> = array_for_select(<span class="variable" style="color: rgb(255, 204, 102);">$array</span>);

<span class="comment" style="color: rgb(150, 152, 150); font-style: italic;">// $result</span>
<span class="keyword" style="color: rgb(204, 153, 204);">Array</span>
(
    [One] =&gt; One
    [Two] =&gt; Two
    [Three] =&gt; Three
);
</code>
</pre>

<h3 id="assoc_array_prop(array-&amp;arr:null,prop:id)" style="font-size: 16px; margin-top: 1em; margin-bottom: 1em; color: rgb(84, 84, 84); font-family: Helvetica, Arial, sans-serif; line-height: 22px;">assoc_array_prop(array &amp;$arr = null, $prop = &#39;id&#39;)</h3>

<p style="margin: 1em 0px; font-size: 13px; color: rgb(59, 59, 59); font-family: Helvetica, Arial, sans-serif;">Reformat an array so the keys are&nbsp;<code style="font-family: monospace, serif; font-size: 11px; text-shadow: none;">$prop</code>&#39;s value and preserve each items data.</p>

<table cellpadding="0" cellspacing="0" style="border-spacing: 0px; font-size: 12px; width: 590px; color: rgb(34, 34, 34); font-family: Helvetica, Arial, sans-serif;">
	<tbody>
		<tr>
			<th style="background-color: rgb(102, 102, 102); color: rgb(255, 255, 255); text-shadow: none;" width="100">Name</th>
			<th style="background-color: rgb(102, 102, 102); color: rgb(255, 255, 255); text-shadow: none;" width="100">Default</th>
			<th style="background-color: rgb(102, 102, 102); color: rgb(255, 255, 255); text-shadow: none;" width="100">Required</th>
			<th style="background-color: rgb(102, 102, 102); color: rgb(255, 255, 255); text-shadow: none;">Description</th>
		</tr>
		<tr>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">array</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">&nbsp;</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">Yes</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">The Array of data. Assigned by reference.</td>
		</tr>
		<tr>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">prop</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">id</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">No</td>
			<td style="border-bottom-style: solid; border-bottom-color: rgb(204, 204, 204);">The&nbsp;<em>key</em>&nbsp;to the new keys value</td>
		</tr>
	</tbody>
</table>

<pre style="font-family: monospace, serif; font-size: 16px; white-space: pre-wrap; word-wrap: break-word; color: rgb(34, 34, 34); line-height: 22px;">


<code class="php" style="font-family: monospace, serif; font-size: 11px; text-shadow: none; display: block; padding: 1em; background-color: rgb(71, 73, 73); color: rgb(209, 217, 225); border-top-left-radius: 3px; border-top-right-radius: 3px; border-bottom-right-radius: 3px; border-bottom-left-radius: 3px; background-position: initial initial; background-repeat: initial initial;"><span class="comment" style="color: rgb(150, 152, 150); font-style: italic;">// data</span>
<span class="variable" style="color: rgb(255, 204, 102);">$array</span> = <span class="keyword" style="color: rgb(204, 153, 204);">array</span>(
    <span class="keyword" style="color: rgb(204, 153, 204);">array</span>(<span class="string" style="color: rgb(138, 190, 183);">&#39;id&#39;</span> =&gt; <span class="number" style="color: rgb(249, 145, 87);">1</span>, <span class="string" style="color: rgb(138, 190, 183);">&#39;title&#39;</span> =&gt; <span class="string" style="color: rgb(138, 190, 183);">&#39;One&#39;</span>, <span class="string" style="color: rgb(138, 190, 183);">&#39;order&#39;</span> =&gt; <span class="number" style="color: rgb(249, 145, 87);">2</span>),
    <span class="keyword" style="color: rgb(204, 153, 204);">array</span>(<span class="string" style="color: rgb(138, 190, 183);">&#39;id&#39;</span> =&gt; <span class="number" style="color: rgb(249, 145, 87);">3</span>, <span class="string" style="color: rgb(138, 190, 183);">&#39;title&#39;</span> =&gt; <span class="string" style="color: rgb(138, 190, 183);">&#39;Three&#39;</span>, <span class="string" style="color: rgb(138, 190, 183);">&#39;order&#39;</span> =&gt; <span class="number" style="color: rgb(249, 145, 87);">1</span>),
    <span class="keyword" style="color: rgb(204, 153, 204);">array</span>(<span class="string" style="color: rgb(138, 190, 183);">&#39;id&#39;</span> =&gt; <span class="number" style="color: rgb(249, 145, 87);">4</span>, <span class="string" style="color: rgb(138, 190, 183);">&#39;title&#39;</span> =&gt; <span class="string" style="color: rgb(138, 190, 183);">&#39;Four&#39;</span>, <span class="string" style="color: rgb(138, 190, 183);">&#39;order&#39;</span> =&gt; <span class="number" style="color: rgb(249, 145, 87);">3</span>)
);

<span class="comment" style="color: rgb(150, 152, 150); font-style: italic;">// reformat</span>
assoc_array_prop(<span class="variable" style="color: rgb(255, 204, 102);">$array</span>, <span class="string" style="color: rgb(138, 190, 183);">&#39;id&#39;</span>);

<span class="comment" style="color: rgb(150, 152, 150); font-style: italic;">// result</span>
<span class="keyword" style="color: rgb(204, 153, 204);">Array</span>
(
    [<span class="number" style="color: rgb(249, 145, 87);">1</span>] =&gt; <span class="keyword" style="color: rgb(204, 153, 204);">Array</span>
        (
            [id] =&gt; <span class="number" style="color: rgb(249, 145, 87);">1</span>
            [title] =&gt; One
            [order] =&gt; <span class="number" style="color: rgb(249, 145, 87);">2</span>
        )

    [<span class="number" style="color: rgb(249, 145, 87);">3</span>] =&gt; <span class="keyword" style="color: rgb(204, 153, 204);">Array</span>
        (
            [id] =&gt; <span class="number" style="color: rgb(249, 145, 87);">3</span>
            [title] =&gt; Three
            [order] =&gt; <span class="number" style="color: rgb(249, 145, 87);">1</span>
        )

    [<span class="number" style="color: rgb(249, 145, 87);">4</span>] =&gt; <span class="keyword" style="color: rgb(204, 153, 204);">Array</span>
        (
            [id] =&gt; <span class="number" style="color: rgb(249, 145, 87);">4</span>
            [title] =&gt; Four
            [order] =&gt; <span class="number" style="color: rgb(249, 145, 87);">3</span>
        )

)</code>
</pre>
