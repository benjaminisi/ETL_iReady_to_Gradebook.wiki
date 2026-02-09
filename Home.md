Welcome to the ETL_iReady_to_Gradebook wiki!

ChatGPT 5.2 teacher prompt


<h3 data-start="529" data-end="546">TASK OVERVIEW</h3>
<p data-start="548" data-end="674">I need to create an <strong data-start="568" data-end="607">Excel Power Query solution (M code)</strong> that produces a <strong data-start="624" data-end="673">CSV ready for import into Schoology Gradebook</strong>.</p>
<p data-start="676" data-end="801">The solution must work on <strong data-start="702" data-end="719">Excel for Mac</strong>, avoid known Mac Power Query bugs, and be reusable across multiple class folders.</p>
<p data-start="803" data-end="877">This is <strong data-start="811" data-end="830">not exploratory</strong> — I need a <strong data-start="842" data-end="876">final, production-ready script</strong>.</p>
<hr data-start="879" data-end="882">
<h2 data-start="884" data-end="917">1️⃣ FILES AND FOLDER STRUCTURE</h2>
<p data-start="919" data-end="949">Each class has its own folder:</p>
<pre class="overflow-visible! px-0!" data-start="951" data-end="988"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Per1/
Per3/
Per4/
Per6/
Per7/
</span></span></code></div></div></pre>
<p data-start="990" data-end="1039">Each folder contains exactly <strong data-start="1019" data-end="1038">three CSV files</strong>:</p>
<pre class="overflow-visible! px-0!" data-start="1041" data-end="1216"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Gradebook.csv        ← </span><span><span class="hljs-keyword">export</span></span><span> of current Schoology Gradebook
IReady_BOY.csv       ← iReady Beginning-of-Year </span><span><span class="hljs-keyword">export</span></span><span>
IReady_MOY.csv       ← iReady Middle-of-Year </span><span><span class="hljs-keyword">export</span></span><span>
</span></span></code></div></div></pre>
<p data-start="1218" data-end="1329">The Excel workbook (<code data-start="1238" data-end="1245">.xlsx</code>) lives in the <strong data-start="1260" data-end="1275">same folder</strong> and is used only to run Power Query and export a CSV.</p>
<hr data-start="1331" data-end="1334">
<h2 data-start="1336" data-end="1374">2️⃣ PLATFORM CONSTRAINTS (CRITICAL)</h2>
<ul data-start="1376" data-end="1762">
<li data-start="1376" data-end="1395">
<p data-start="1378" data-end="1395">Excel <strong data-start="1384" data-end="1395">for Mac</strong></p>
</li>
<li data-start="1396" data-end="1603">
<p data-start="1398" data-end="1425">Power Query has known bugs:</p>
<ul data-start="1428" data-end="1603">
<li data-start="1428" data-end="1505">
<p data-start="1430" data-end="1505"><code data-start="1430" data-end="1446">Folder.Files()</code> <strong data-start="1447" data-end="1467">must NOT be used</strong> (causes <code data-start="1476" data-end="1497">AutoRemovedColumns1</code> errors)</p>
</li>
<li data-start="1508" data-end="1561">
<p data-start="1510" data-end="1561">Queries must use <strong data-start="1527" data-end="1561">direct <code data-start="1536" data-end="1553">File.Contents()</code> paths</strong></p>
</li>
<li data-start="1564" data-end="1603">
<p data-start="1566" data-end="1603">Column removal via UI must be avoided</p>
</li>
</ul>
</li>
<li data-start="1604" data-end="1762">
<p data-start="1606" data-end="1628">The final script must:</p>
<ul data-start="1631" data-end="1762">
<li data-start="1631" data-end="1667">
<p data-start="1633" data-end="1667">Be pasted into <strong data-start="1648" data-end="1667">Advanced Editor</strong></p>
</li>
<li data-start="1670" data-end="1706">
<p data-start="1672" data-end="1706">Load cleanly with <strong data-start="1690" data-end="1706">Close &amp; Load</strong></p>
</li>
<li data-start="1709" data-end="1762">
<p data-start="1711" data-end="1762">Not trigger privacy or <code data-start="1734" data-end="1755">AutoRemovedColumns1</code> errors</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1764" data-end="1767">
<h2 data-start="1769" data-end="1799">3️⃣ GOAL OUTPUT (FINAL CSV)</h2>
<p data-start="1801" data-end="1838">The output CSV must contain <strong data-start="1829" data-end="1837">only</strong>:</p>
<h3 data-start="1840" data-end="1884">Student identifiers (from Gradebook.csv)</h3>
<ul data-start="1885" data-end="1932">
<li data-start="1885" data-end="1899">
<p data-start="1887" data-end="1899"><code data-start="1887" data-end="1899">First Name</code></p>
</li>
<li data-start="1900" data-end="1913">
<p data-start="1902" data-end="1913"><code data-start="1902" data-end="1913">Last Name</code></p>
</li>
<li data-start="1914" data-end="1932">
<p data-start="1916" data-end="1932"><code data-start="1916" data-end="1932">Unique User ID</code></p>
</li>
</ul>
<h3 data-start="1934" data-end="1981">Assignment columns (BOY + MOY results only)</h3>
<ul data-start="1982" data-end="2132">
<li data-start="1982" data-end="2036">
<p data-start="1984" data-end="2036">Clean assignment names (no parentheses, no metadata)</p>
</li>
<li data-start="2037" data-end="2072">
<p data-start="2039" data-end="2072">Values normalized per rules below</p>
</li>
<li data-start="2073" data-end="2132">
<p data-start="2075" data-end="2132">Headers must match Schoology assignment names <strong data-start="2121" data-end="2132">exactly</strong></p>
</li>
</ul>
<p data-start="2134" data-end="2172">No other Gradebook columns may appear.</p>
<hr data-start="2174" data-end="2177">
<h2 data-start="2179" data-end="2207">4️⃣ STUDENT MATCHING RULE</h2>
<p data-start="2209" data-end="2240">Students must be matched using:</p>
<pre class="overflow-visible! px-0!" data-start="2242" data-end="2317"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>StudentKey </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-built_in">UPPER</span></span><span>(</span><span><span class="hljs-built_in">TRIM</span></span><span>(</span><span><span class="hljs-keyword">Last</span></span><span> Name)) </span><span><span class="hljs-operator">&amp;</span></span><span> "," </span><span><span class="hljs-operator">&amp;</span></span><span> </span><span><span class="hljs-built_in">UPPER</span></span><span>(</span><span><span class="hljs-built_in">TRIM</span></span><span>(</span><span><span class="hljs-keyword">First</span></span><span> Name))
</span></span></code></div></div></pre>
<p data-start="2319" data-end="2348">This key must be created for:</p>
<ul data-start="2349" data-end="2398">
<li data-start="2349" data-end="2364">
<p data-start="2351" data-end="2364">Gradebook.csv</p>
</li>
<li data-start="2365" data-end="2381">
<p data-start="2367" data-end="2381">IReady_BOY.csv</p>
</li>
<li data-start="2382" data-end="2398">
<p data-start="2384" data-end="2398">IReady_MOY.csv</p>
</li>
</ul>
<hr data-start="2400" data-end="2403">
<h2 data-start="2405" data-end="2445">5️⃣ IREADY → GRADEBOOK COLUMN MAPPING</h2>
<p data-start="2447" data-end="2506">Use <strong data-start="2451" data-end="2476">iReady column headers</strong> (not letters, not positions).</p>
<p data-start="2508" data-end="2542">Ignore column letters — they vary.</p>
<h3 data-start="2544" data-end="2561">Mapping table</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
iReady Column Header | BOY → Gradebook Assignment Name | MOY → Gradebook Assignment Name
-- | -- | --
Scale Score | BOY iReady overall numeric score | MOY iReady overall numeric score
Geometry Placement | GEO BOY iReady Results | GEO MOY iReady Results
Algebra and Algebraic Thinking Placement | ALG iReady BOY results | ALG iReady MOY results
Number and Operations Placement | NO iReady BOY results | NO iReady MOY results
Measurement and Data Placement | MS BOY iReady Results | MS MOY iReady Results
Overall Placement | BOY Overall Grade Level Placement | MOY Overall Grade Level Placement
Percentile Rank | BOY iReady Percentile placement | MOY iReady Percentile placement

</div></div>
<p data-start="3352" data-end="3445">This mapping must be defined <strong data-start="3381" data-end="3389">once</strong> (e.g., a <code data-start="3399" data-end="3410">ColumnMap</code> list) and reused programmatically.</p>
<hr data-start="3447" data-end="3450">
<h2 data-start="3452" data-end="3507">6️⃣ GRADEBOOK HEADER MATCHING RULES (VERY IMPORTANT)</h2>
<p data-start="3509" data-end="3604">The Gradebook.csv column headers contain <strong data-start="3550" data-end="3573">extraneous metadata</strong> appended in parentheses, e.g.:</p>
<pre class="overflow-visible! px-0!" data-start="3606" data-end="3777"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>BOY Overall  Grade Level </span><span><span class="hljs-title function_">Placement</span></span><span> </span><span><span class="hljs-params">(Max Points: <span class="hljs-number">100</span></span></span><span>, Grading Category: LAUSD Tests (not graded))
BOY iReady overall numeric </span><span><span class="hljs-title function_">score</span></span><span> </span><span><span class="hljs-params">(Accommodations Offered/Received)</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="3779" data-end="3815">When MATCHING Gradebook columns:</h3>
<ul data-start="3816" data-end="4031">
<li data-start="3816" data-end="3856">
<p data-start="3818" data-end="3856"><strong data-start="3818" data-end="3856">Ignore ALL text inside parentheses</strong></p>
</li>
<li data-start="3857" data-end="3986">
<p data-start="3859" data-end="3880">Normalize whitespace:</p>
<ul data-start="3883" data-end="3986">
<li data-start="3883" data-end="3918">
<p data-start="3885" data-end="3918">Collapse multiple spaces into one</p>
</li>
<li data-start="3921" data-end="3951">
<p data-start="3923" data-end="3951">Trim leading/trailing spaces</p>
</li>
<li data-start="3954" data-end="3986">
<p data-start="3956" data-end="3986">Remove non-printing characters</p>
</li>
</ul>
</li>
<li data-start="3987" data-end="4031">
<p data-start="3989" data-end="4031">Match only on the <strong data-start="4007" data-end="4031">base assignment name</strong></p>
</li>
</ul>
<h3 data-start="4033" data-end="4064">When OUTPUTTING the result:</h3>
<ul data-start="4065" data-end="4153">
<li data-start="4065" data-end="4108">
<p data-start="4067" data-end="4108"><strong data-start="4067" data-end="4108">Do NOT include any parenthetical text</strong></p>
</li>
<li data-start="4109" data-end="4153">
<p data-start="4111" data-end="4153">Output only the clean base assignment name</p>
</li>
</ul>
<h3 data-start="4155" data-end="4166">Example</h3>
<pre class="overflow-visible! px-0!" data-start="4167" data-end="4332"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>MATCH:
</span><span><span class="hljs-string">"BOY Overall  Grade Level Placement (Max Points: 100, Grading Category: LAUSD Tests (not graded))"</span></span><span>

</span><span><span class="hljs-literal">OUTPUT</span></span><span> HEADER:
</span><span><span class="hljs-string">"BOY Overall Grade Level Placement"</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="4334" data-end="4337">
<h2 data-start="4339" data-end="4400">7️⃣ VALUE CLEANING RULES (APPLY TO ALL ASSIGNMENT COLUMNS)</h2>
<p data-start="4402" data-end="4435">Transform cell values as follows:</p>
<ol data-start="4437" data-end="4635">
<li data-start="4437" data-end="4466">
<p data-start="4440" data-end="4466">Strip leading <code data-start="4454" data-end="4464">"Grade "</code></p>
</li>
<li data-start="4467" data-end="4517">
<p data-start="4470" data-end="4517">Strip trailing <code data-start="4485" data-end="4491">"st"</code>, <code data-start="4493" data-end="4499">"nd"</code>, <code data-start="4501" data-end="4507">"rd"</code>, <code data-start="4509" data-end="4515">"th"</code></p>
</li>
<li data-start="4518" data-end="4544">
<p data-start="4521" data-end="4544"><code data-start="4521" data-end="4532">"Early 8"</code> → <code data-start="4535" data-end="4542">"8.1"</code></p>
</li>
<li data-start="4545" data-end="4569">
<p data-start="4548" data-end="4569"><code data-start="4548" data-end="4557">"Mid 8"</code> → <code data-start="4560" data-end="4567">"8.5"</code></p>
</li>
<li data-start="4570" data-end="4595">
<p data-start="4573" data-end="4595"><code data-start="4573" data-end="4583">"Late 8"</code> → <code data-start="4586" data-end="4593">"8.9"</code></p>
</li>
<li data-start="4596" data-end="4635">
<p data-start="4599" data-end="4635"><code data-start="4599" data-end="4616">"Not Completed"</code> → <strong data-start="4619" data-end="4635">blank / null</strong></p>
</li>
</ol>
<p data-start="4637" data-end="4677">All other values pass through unchanged.</p>
<hr data-start="4679" data-end="4682">
<h2 data-start="4684" data-end="4717">8️⃣ ERROR HANDLING REQUIREMENT</h2>
<p data-start="4719" data-end="4772">If a required Gradebook column cannot be found after:</p>
<ul data-start="4773" data-end="4820">
<li data-start="4773" data-end="4795">
<p data-start="4775" data-end="4795">removing parentheses</p>
</li>
<li data-start="4796" data-end="4820">
<p data-start="4798" data-end="4820">normalizing whitespace</p>
</li>
</ul>
<p data-start="4822" data-end="4868">the script must throw a <strong data-start="4846" data-end="4861">clear error</strong>, e.g.:</p>
<pre class="overflow-visible! px-0!" data-start="4870" data-end="4960"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-built_in">Missing</span></span><span> </span><span><span class="hljs-variable">Gradebook</span></span><span> </span><span><span class="hljs-variable">column</span></span><span> </span><span><span class="hljs-punctuation">(</span></span><span><span class="hljs-variable">ignoring</span></span><span> </span><span><span class="hljs-variable">parentheses</span></span><span><span class="hljs-punctuation">)</span></span><span><span class="hljs-operator">:</span></span><span> </span><span><span class="hljs-variable">BOY</span></span><span> </span><span><span class="hljs-variable">Overall</span></span><span> </span><span><span class="hljs-variable">Grade</span></span><span> </span><span><span class="hljs-built_in">Level</span></span><span> </span><span><span class="hljs-variable">Placement</span></span><span>
</span></span></code></div></div></pre>
<p data-start="4962" data-end="4981">No silent failures.</p>
<hr data-start="4983" data-end="4986">
<h2 data-start="4988" data-end="5022">9️⃣ IMPLEMENTATION REQUIREMENTS</h2>
<p data-start="5024" data-end="5049">The chatbot must produce:</p>
<ul data-start="5051" data-end="5318">
<li data-start="5051" data-end="5086">
<p data-start="5053" data-end="5086">A <strong data-start="5055" data-end="5086">single Power Query M script</strong></p>
</li>
<li data-start="5087" data-end="5189">
<p data-start="5089" data-end="5133">Uses <strong data-start="5094" data-end="5128">direct <code data-start="5103" data-end="5120">File.Contents()</code> paths</strong> for:</p>
<ul data-start="5136" data-end="5189">
<li data-start="5136" data-end="5151">
<p data-start="5138" data-end="5151">Gradebook.csv</p>
</li>
<li data-start="5154" data-end="5170">
<p data-start="5156" data-end="5170">IReady_BOY.csv</p>
</li>
<li data-start="5173" data-end="5189">
<p data-start="5175" data-end="5189">IReady_MOY.csv</p>
</li>
</ul>
</li>
<li data-start="5190" data-end="5247">
<p data-start="5192" data-end="5247">The only per-class edits should be <strong data-start="5227" data-end="5247">three file paths</strong></p>
</li>
<li data-start="5248" data-end="5271">
<p data-start="5250" data-end="5271">No UI-generated steps</p>
</li>
<li data-start="5272" data-end="5291">
<p data-start="5274" data-end="5291">No <code data-start="5277" data-end="5291">Folder.Files</code></p>
</li>
<li data-start="5292" data-end="5318">
<p data-start="5294" data-end="5318">No <code data-start="5297" data-end="5318">AutoRemovedColumns1</code></p>
</li>
</ul>
<hr data-start="5320" data-end="5323">
<h2 data-start="5325" data-end="5348">🔟 FINAL EXPECTATION</h2>
<p data-start="5350" data-end="5394">Produce a <strong data-start="5360" data-end="5388">final Power Query script</strong> that:</p>
<ul data-start="5396" data-end="5593">
<li data-start="5396" data-end="5420">
<p data-start="5398" data-end="5420">Works on Excel for Mac</p>
</li>
<li data-start="5421" data-end="5461">
<p data-start="5423" data-end="5461">Can be pasted into <strong data-start="5442" data-end="5461">Advanced Editor</strong></p>
</li>
<li data-start="5462" data-end="5490">
<p data-start="5464" data-end="5490">Runs with <strong data-start="5474" data-end="5490">Close &amp; Load</strong></p>
</li>
<li data-start="5491" data-end="5526">
<p data-start="5493" data-end="5526">Outputs a <strong data-start="5503" data-end="5526">Schoology-ready CSV</strong></p>
</li>
<li data-start="5527" data-end="5593">
<p data-start="5529" data-end="5548">Is reusable across:</p>
<ul data-start="5551" data-end="5593">
<li data-start="5551" data-end="5557">
<p data-start="5553" data-end="5557">Per1</p>
</li>
<li data-start="5560" data-end="5566">
<p data-start="5562" data-end="5566">Per3</p>
</li>
<li data-start="5569" data-end="5575">
<p data-start="5571" data-end="5575">Per4</p>
</li>
<li data-start="5578" data-end="5584">
<p data-start="5580" data-end="5584">Per6</p>
</li>
<li data-start="5587" data-end="5593">
<p data-start="5589" data-end="5593">Per7</p>
</li>
</ul>
</li>
</ul>
<p data-start="5595" data-end="5629">Do not omit any requirement above.</p>
