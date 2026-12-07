
<h3>Minimum Number of Food Buckets to Feed the Hamsters</h3>
<div class="xg0bVG_html" data-qd-rendered-description="" data-track-load="description_content"><p>You are given a <strong>0-indexed</strong> string <code>hamsters</code> where <code>hamsters[i]</code> is either:</p>
<ul>
<li><code>'H'</code> indicating that there is a hamster at index <code>i</code>, or</li>
<li><code>'.'</code> indicating that index <code>i</code> is empty.</li>
</ul>
<p>You will add some number of food buckets at the empty indices in order to feed the hamsters. A hamster can be fed if there is at least one food bucket to its left or to its right. More formally, a hamster at index <code>i</code> can be fed if you place a food bucket at index <code>i - 1</code> <strong>and/or</strong> at index <code>i + 1</code>.</p>
<p>Return <em>the minimum number of food buckets you should <strong>place at empty indices</strong> to feed all the hamsters or </em><code>-1</code><em> if it is impossible to feed all of them</em>.</p>
<p> </p>
<p><span class="float-right -my-0.5 ml-2 inline-flex select-none items-center" data-example-lang-controls=""><span class="inline-flex h-6 items-center rounded-sd-md bg-sd-muted p-0.5" data-example-lang-toggle="" role="group"><button aria-pressed="true" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-sd-border bg-sd-background text-sd-foreground" type="button">Original</button><button aria-pressed="false" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-transparent text-sd-muted-foreground hover:text-sd-foreground" type="button">Python3</button></span></span><strong>Example 1:</strong></p>
<img alt="" src="assets/698e37b36bf94682b818b14269521e31.png" style="width: 482px; height: 162px;"/>
<pre><strong>Input:</strong> hamsters = "H..H"
<strong>Output:</strong> 2
<strong>Explanation:</strong> We place two food buckets at indices 1 and 2.
It can be shown that if we place only one food bucket, one of the hamsters will not be fed.
</pre>
<p><strong>Example 2:</strong></p>
<img alt="" src="assets/99e773f8c386489b867d9ce5eaf44e17.png" style="width: 602px; height: 162px;"/>
<pre><strong>Input:</strong> hamsters = ".H.H."
<strong>Output:</strong> 1
<strong>Explanation:</strong> We place one food bucket at index 2.
</pre>
<p><strong>Example 3:</strong></p>
<img alt="" src="assets/44936311c1f54335a5b9b73a8857a8e9.png" style="width: 602px; height: 162px;"/>
<pre><strong>Input:</strong> hamsters = ".HHH."
<strong>Output:</strong> -1
<strong>Explanation:</strong> If we place a food bucket at every empty index as shown, the hamster at index 2 will not be able to eat.
</pre>
<p> </p>
<p><strong>Constraints:</strong></p>
<ul>
<li><code>1 &lt;= hamsters.length &lt;= 10<sup>5</sup></code></li>
<li><code>hamsters[i]</code> is either<code>'H'</code> or <code>'.'</code>.</li>
</ul>
</div>
