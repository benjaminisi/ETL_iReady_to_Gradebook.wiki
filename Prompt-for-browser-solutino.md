


<blockquote data-start="464" data-end="3693"><p data-start="466" data-end="690">I need you to build a <strong data-start="488" data-end="534">single-page HTML + JavaScript browser tool</strong> that runs <strong data-start="545" data-end="565">entirely locally</strong> (no server, no cloud, no external uploads) to merge and fill a Schoology gradebook CSV using iReady BOY and MOY CSV exports.</p>
<h3 data-start="695" data-end="716">HARD REQUIREMENTS</h3>
<ul data-start="719" data-end="991">
<li data-start="719" data-end="768">
<p data-start="721" data-end="768">Must be <strong data-start="729" data-end="749">100% client-side</strong> (plain HTML + JS).</p>
</li>
<li data-start="771" data-end="834">
<p data-start="773" data-end="834">Must work by opening the file locally in a browser (file://).</p>
</li>
<li data-start="837" data-end="901">
<p data-start="839" data-end="901">Must NOT send data anywhere (no fetch, no APIs, no analytics).</p>
</li>
<li data-start="904" data-end="955">
<p data-start="906" data-end="955">All CSV parsing and processing happens in memory.</p>
</li>
<li data-start="958" data-end="989">
<p data-start="960" data-end="989">Output is a downloadable CSV.</p>
</li>
</ul>
<h3 data-start="994" data-end="1039">INPUT FILES (USER SELECTS VIA FILE INPUT)</h3>
<ol data-start="1042" data-end="1125">
<li data-start="1042" data-end="1079">
<p data-start="1045" data-end="1079"><code data-start="1045" data-end="1060">Gradebook.csv</code> (Schoology export)</p>
</li>
<li data-start="1082" data-end="1101">
<p data-start="1085" data-end="1101"><code data-start="1085" data-end="1101">IReady_BOY.csv</code></p>
</li>
<li data-start="1104" data-end="1123">
<p data-start="1107" data-end="1123"><code data-start="1107" data-end="1123">IReady_MOY.csv</code></p>
</li>
</ol>
<h3 data-start="1128" data-end="1153">STUDENT MATCHING RULE</h3>
<p data-start="1156" data-end="1190">Create a StudentKey for all files:</p>
<pre class="overflow-visible! px-0!" data-start="1193" data-end="1272"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>StudentKey </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-built_in">UPPER</span></span><span>(</span><span><span class="hljs-built_in">TRIM</span></span><span>(</span><span><span class="hljs-keyword">Last</span></span><span> Name)) </span><span><span class="hljs-operator">+</span></span><span> "," </span><span><span class="hljs-operator">+</span></span><span> </span><span><span class="hljs-built_in">UPPER</span></span><span>(</span><span><span class="hljs-built_in">TRIM</span></span><span>(</span><span><span class="hljs-keyword">First</span></span><span> Name))
</span></span></code></div></div></pre>
<h3 data-start="1277" data-end="1307">IREADY → GRADEBOOK MAPPING</h3>
<p data-start="1310" data-end="1348">Use <strong data-start="1314" data-end="1347">column headers, not positions</strong>.</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
iReady Column Header | BOY Gradebook Assignment | MOY Gradebook Assignment
-- | -- | --
Scale Score | BOY iReady overall numeric score | MOY iReady overall numeric score
Geometry Placement | GEO BOY iReady Results | GEO MOY iReady Results
Algebra and Algebraic Thinking Placement | ALG iReady BOY results | ALG iReady MOY results
Number and Operations Placement | NO iReady BOY results | NO iReady MOY results
Measurement and Data Placement | MS BOY iReady Results | MS MOY iReady Results
Overall Placement | BOY Overall Grade Level Placement | MOY Overall Grade Level Placement
Percentile Rank | BOY iReady Percentile placement | MOY iReady Percentile placement

</div></div>
<p data-start="2132" data-end="2199">Define this mapping <strong data-start="2152" data-end="2160">once</strong> in code and reuse it programmatically.</p>
<h3 data-start="2204" data-end="2239">GRADEBOOK COLUMN MATCHING RULES</h3>
<p data-start="2242" data-end="2274">When matching Gradebook headers:</p>
<ul data-start="2277" data-end="2459">
<li data-start="2277" data-end="2313">
<p data-start="2279" data-end="2313">Ignore all text inside parentheses</p>
</li>
<li data-start="2316" data-end="2371">
<p data-start="2318" data-end="2371">Normalize whitespace (collapse multiple spaces, trim)</p>
</li>
<li data-start="2374" data-end="2406">
<p data-start="2376" data-end="2406">Remove non-printing characters</p>
</li>
<li data-start="2409" data-end="2457">
<p data-start="2411" data-end="2457">Match ONLY on the cleaned base assignment name</p>
</li>
</ul>
<p data-start="2462" data-end="2465">If:</p>
<ul data-start="2468" data-end="2603">
<li data-start="2468" data-end="2528">
<p data-start="2470" data-end="2528">No matching Gradebook column is found → show a clear error</p>
</li>
<li data-start="2531" data-end="2601">
<p data-start="2533" data-end="2601">More than one match is found → show a clear “duplicate column” error</p>
</li>
</ul>
<h3 data-start="2606" data-end="2663">VALUE CLEANING RULES (APPLY TO ALL ASSIGNMENT VALUES)</h3>
<ul data-start="2666" data-end="2880">
<li data-start="2666" data-end="2692">
<p data-start="2668" data-end="2692">Strip leading <code data-start="2682" data-end="2692">"Grade "</code></p>
</li>
<li data-start="2695" data-end="2742">
<p data-start="2697" data-end="2742">Strip trailing <code data-start="2712" data-end="2718">"st"</code>, <code data-start="2720" data-end="2726">"nd"</code>, <code data-start="2728" data-end="2734">"rd"</code>, <code data-start="2736" data-end="2742">"th"</code></p>
</li>
<li data-start="2745" data-end="2768">
<p data-start="2747" data-end="2768"><code data-start="2747" data-end="2758">"Early 8"</code> → <code data-start="2761" data-end="2768">"8.1"</code></p>
</li>
<li data-start="2771" data-end="2792">
<p data-start="2773" data-end="2792"><code data-start="2773" data-end="2782">"Mid 8"</code> → <code data-start="2785" data-end="2792">"8.5"</code></p>
</li>
<li data-start="2795" data-end="2817">
<p data-start="2797" data-end="2817"><code data-start="2797" data-end="2807">"Late 8"</code> → <code data-start="2810" data-end="2817">"8.9"</code></p>
</li>
<li data-start="2820" data-end="2847">
<p data-start="2822" data-end="2847"><code data-start="2822" data-end="2839">"Not Completed"</code> → blank</p>
</li>
<li data-start="2850" data-end="2878">
<p data-start="2852" data-end="2878">All other values unchanged</p>
</li>
</ul>
<h3 data-start="2883" data-end="2906">OUTPUT REQUIREMENTS</h3>
<ul data-start="2909" data-end="3141">
<li data-start="2909" data-end="2983">
<p data-start="2911" data-end="2983">Output must look like a <strong data-start="2935" data-end="2983">Schoology gradebook export with edited cells</strong></p>
</li>
<li data-start="2986" data-end="3010">
<p data-start="2988" data-end="3010">Do NOT add new columns</p>
</li>
<li data-start="3013" data-end="3036">
<p data-start="3015" data-end="3036">Do NOT rename columns</p>
</li>
<li data-start="3039" data-end="3075">
<p data-start="3041" data-end="3075">Only fill existing Gradebook cells</p>
</li>
<li data-start="3078" data-end="3139">
<p data-start="3080" data-end="3139">Headers must match Schoology exactly (no parentheses added)</p>
</li>
</ul>
<h3 data-start="3144" data-end="3163">UI REQUIREMENTS</h3>
<ul data-start="3166" data-end="3447">
<li data-start="3166" data-end="3285">
<p data-start="3168" data-end="3183">Simple UI with:</p>
<ul data-start="3188" data-end="3285">
<li data-start="3188" data-end="3203">
<p data-start="3190" data-end="3203">3 file inputs</p>
</li>
<li data-start="3208" data-end="3228">
<p data-start="3210" data-end="3228">A “Process” button</p>
</li>
<li data-start="3233" data-end="3255">
<p data-start="3235" data-end="3255">Clear error messages</p>
</li>
<li data-start="3260" data-end="3285">
<p data-start="3262" data-end="3285">A “Download CSV” button</p>
</li>
</ul>
</li>
<li data-start="3288" data-end="3335">
<p data-start="3290" data-end="3335">No frameworks required (vanilla JS preferred)</p>
</li>
<li data-start="3338" data-end="3445">
<p data-start="3340" data-end="3445">If you use a library (e.g. PapaParse), include it via local <code data-start="3400" data-end="3410">&lt;script&gt;</code> and explain how to save it locally</p>
</li>
</ul>
<h3 data-start="3450" data-end="3465">DELIVERABLE</h3>
<ul data-start="3468" data-end="3619">
<li data-start="3468" data-end="3521">
<p data-start="3470" data-end="3521">Provide a <strong data-start="3480" data-end="3500">single HTML file</strong> containing all logic</p>
</li>
<li data-start="3524" data-end="3567">
<p data-start="3526" data-end="3567">Include comments explaining the key steps</p>
</li>
<li data-start="3570" data-end="3617">
<p data-start="3572" data-end="3617">Assume the user is a teacher, not a developer</p>
</li>
</ul>
<p data-start="3622" data-end="3693">Build this so it is reliable, deterministic, and safe for student data.</p>
</blockquote>
<hr data-start="3695" data-end="3698">
<h2 data-start="3700" data-end="3728">💡 HOW TO USE THIS PROMPT</h2>
<ol data-start="3730" data-end="4010">
<li data-start="3730" data-end="3767">
<p data-start="3733" data-end="3767">Paste it into ChatGPT (or similar)</p>
</li>
<li data-start="3768" data-end="3801">
<p data-start="3771" data-end="3801">Ask for the <strong data-start="3783" data-end="3801">full HTML file</strong></p>
</li>
<li data-start="3802" data-end="3884">
<p data-start="3805" data-end="3839">Save the output as something like:</p>
<pre class="overflow-visible! px-0!" data-start="3843" data-end="3884"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>schoology_iready_local.html
</span></span></code></div></div></pre>
</li>
<li data-start="3885" data-end="3922">
<p data-start="3888" data-end="3922">Open it in Chrome / Edge / Firefox</p>
</li>
<li data-start="3923" data-end="3948">
<p data-start="3926" data-end="3948">Select your three CSVs</p>
</li>
<li data-start="3949" data-end="3987">
<p data-start="3952" data-end="3987">Download the finished Gradebook CSV</p>
</li>
<li data-start="3988" data-end="4010">
<p data-start="3991" data-end="4010">Upload to Schoology</p>
</li>
</ol>
<p data-start="4012" data-end="4077">No Excel.<br data-start="4021" data-end="4024">
No Power Query.<br data-start="4039" data-end="4042">
No privacy engine.<br data-start="4060" data-end="4063">
No cloud risk.</p>
