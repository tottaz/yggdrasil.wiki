<div><span style="background-color:rgb(255, 255, 255); color:rgb(51, 51, 51); font-family:helvetica,arial,freesans,clean,sans-serif; font-size:15px; line-height:25px">The Map module is an simple example on how to build a module, the module makes use of some best practices (like using My_Model to database interaction) and also the use of an external javascript library.</span>

<div>
<h1><span style="font-size:24px; line-height:1.5">Controller</span></h1>

<div style="margin-bottom: 0.1em;"><span style="font-size:14px"><span style="font-family:arial,helvetica,sans-serif"><span style="color:rgb(42, 42, 42); line-height:18px">The controller interprets the mouse and keyboard inputs from the user, informing the model and/or the view to change as appropriate.</span></span></span></div>

<div>
<div><code class="php" style="font-family: monospace, serif; font-size: 11px; text-shadow: none; display: block; padding: 1em; background-color: rgb(71, 73, 73); color: rgb(209, 217, 225); border-top-left-radius: 3px; border-top-right-radius: 3px; border-bottom-right-radius: 3px; border-bottom-left-radius: 3px;"><span style="font-size:14px; line-height:1.5">class Maps extends Admin_Controller {</span><br />
<br />
<span style="font-size:11px; line-height:1.5">public function __construct() {</span><br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; parent::__construct();<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;</span><br />
<span style="color:#40e0d0"><span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; // Load the models</span></span><br />
<span style="font-size:11px; line-height:1.5"><span style="color:#40e0d0">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; $this-&gt;load-&gt;model(&#39;Maps_m&#39;, &#39;&#39;, true);</span><br />
<span style="color:#afeeee">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; // Load helpers</span></span><br />
<span style="color:#afeeee"><span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; $this-&gt;load-&gt;helper(&#39;array&#39;);</span></span><br />
<span style="font-size:11px; line-height:1.5">} &nbsp; &nbsp;</span></code></div>

<div><code class="php" style="font-family: monospace, serif; font-size: 11px; text-shadow: none; display: block; padding: 1em; background-color: rgb(71, 73, 73); color: rgb(209, 217, 225); border-top-left-radius: 3px; border-top-right-radius: 3px; border-bottom-right-radius: 3px; border-bottom-left-radius: 3px;">&nbsp; &nbsp; public function index() {<br />
<span style="color:#ffa07a">&nbsp; &nbsp; &nbsp; &nbsp; //Call Model to get map data</span><br />
<span style="font-size:11px; line-height:1.5"><span style="color:#ffa07a">&nbsp; &nbsp; &nbsp; &nbsp; $data = $this-&gt;Maps_m-&gt;get_map_country();</span><br />
<span style="color:#ffff00">&nbsp; &nbsp; &nbsp; &nbsp; //pass the map data to the template</span></span><br />
<span style="color:#ffff00"><span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp; &nbsp; $this-&gt;template-&gt;graph = $data; &nbsp; &nbsp; &nbsp; &nbsp;</span></span><br />
<span style="color:#00ff00"><span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp; &nbsp; // Build the template and load the view</span><br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp; &nbsp; $this-&gt;template-&gt;build(&#39;maps&#39;); &nbsp;</span></span><br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; } &nbsp; &nbsp; &nbsp;</span><br />
<span style="font-size:11px; line-height:1.5">}</span></code></div>

<h1>Model</h1>

<p><span style="font-size:14px"><span style="font-family:arial,helvetica,sans-serif"><span style="color:rgb(42, 42, 42); line-height:18px">The model manages the behavior and data of the application domain, responds to requests for information about its state (usually from the view), and responds to instructions to change state (usually from the controller).</span></span></span></p>
</div>
</div>

<div>
<div>
<div><code class="php" style="font-family: monospace, serif; font-size: 11px; text-shadow: none; display: block; padding: 1em; background-color: rgb(71, 73, 73); color: rgb(209, 217, 225); border-top-left-radius: 3px; border-top-right-radius: 3px; border-bottom-right-radius: 3px; border-bottom-left-radius: 3px;">class Maps_m extends My_Model {<br />
<span style="color:#00ff00"><span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; /**</span><br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp;* @var string The name of the clients table</span><br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp;*/</span><br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp; &nbsp; protected $table = &#39;news_items&#39;;</span></span><br />
<br />
<span style="color:#00ffff"><span style="font-size:11px; line-height:1.5">// Get all the countries from the media table</span></span><br />
<span style="color:#dda0dd"><span style="font-size:11px; line-height:1.5">public function get_map_country() {<br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; return $this-&gt;db</span><br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -&gt;select(&quot;geo_country.country, COUNT( * ) as mediahits&quot;, false)</span><br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -&gt;join(&#39;news_item_country&#39;, &#39;news_item_country.id=news_items.country&#39;) &nbsp;</span><br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -&gt;join(&#39;country&#39;, &#39;news_item_country.country=country.id&#39;)</span><br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -&gt;join(&#39;geo_country&#39;, &#39;geo_country.id=country.geo_country&#39;) &nbsp;</span><br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -&gt;where(&#39;news_items.deleted&#39;, &#39;0&#39;)</span><br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -&gt;group_by(&#39;geo_country.country&#39;)</span><br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -&gt;get(&#39;news_items&#39;)</span><br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -&gt;result_array();</span><br />
<span style="font-size:11px; line-height:1.5">}</span></span></span></code></div>

<div>&nbsp;</div>
</div>
</div>

<div>
<h1>View</h1>

<div style="margin-bottom: 0.1em;"><span style="font-size:14px"><span style="font-family:arial,helvetica,sans-serif"><span style="color:rgb(42, 42, 42); line-height:18px">The view manages the display of information.</span></span></span></div>

<div>
<div>
<div><code class="php" style="font-family: monospace, serif; font-size: 11px; text-shadow: none; display: block; padding: 1em; background-color: rgb(71, 73, 73); color: rgb(209, 217, 225); border-top-left-radius: 3px; border-top-right-radius: 3px; border-bottom-right-radius: 3px; border-bottom-left-radius: 3px;">&lt;script type=&#39;text/javascript&#39; src=&#39;<a href="https://www.google.com/jsapi'%3E%3C/script%3E" rel="external">https://www.google.com/jsapi&#39;&gt;&lt;/script&gt;</a>;<br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &lt;script type=&#39;text/javascript&#39;&gt;</span><br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp;google.load(&#39;visualization&#39;, &#39;1&#39;, {&#39;packages&#39;: [&#39;geochart&#39;]});</span><br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp;google.setOnLoadCallback(drawRegionsMap);</span><br />
<br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp; function drawRegionsMap() {</span><span style="font-size:11px; line-height:1.5">&nbsp;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; var data = google.visualization.arrayToDataTable([<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;</span> <span style="font-size:11px; line-height:1.5">[&#39;Country&#39;, &#39;Media Hits&#39;],<br />
<span style="color:#ffd700">&nbsp; &nbsp; &nbsp; &nbsp;&nbsp;</span></span><span style="color:#ffd700"><span style="font-size:11px; line-height:1.5">&nbsp; &lt;?php foreach ($graph as $graphs) { ?&gt;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;</span><span style="font-size:11px; line-height:1.5">[&#39;&lt;?php echo $graphs[&#39;country&#39;]; ?&gt;&#39;, &lt;?php echo $graphs[&#39;mediahits&#39;]; ?&gt;],<br />
&nbsp; &nbsp; &nbsp; &nbsp;&nbsp;</span><span style="font-size:11px; line-height:1.5">&lt;?php } ?&gt;</span></span><br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp; &nbsp; ]);</span><br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp; &nbsp; var options = {};</span><br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp; &nbsp; var chart = new google.visualization.GeoChart(document.getElementById(&#39;chart_div&#39;));</span><br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp; &nbsp; chart.draw(data, options);</span><br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; };</span><br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &lt;/script&gt;</span><span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; &nbsp; &nbsp;&nbsp;</span><br />
<br />
<span style="font-size:11px; line-height:1.5">&nbsp; &nbsp; <span style="color:#ffff00">&lt;div id=&quot;chart_div&quot; style=&quot;width: 100%; height: 500px;&quot;&gt;&lt;/div&gt;</span></span></code></div>
</div>

<div>&nbsp;</div>
</div>

<div>&nbsp;</div>
</div>

<div>&nbsp;</div>
