<p>Most JAVA developers are using Maps and especially HashMaps. A HashMap is a simple yet powerful way to store and get data. But how many developers know how a HashMap works internally? A few days ago, I’ve read a huge part of the source code of java.util.HashMap (in Java 7 then Java 8) in order to have a deep understanding of this fundamental data structure. In this post, I’ll explain the implementation of java.util.HashMap, present what’s new in the JAVA 8 implementation and talk about performance, memory and known issues when using HashMaps.</p>
<div id="toc_container" class="no_bullets"><p class="toc_title">Contents</p><ul class="toc_list"><li><a href="#Internal_storage"><span class="toc_number toc_depth_1">1</span> Internal storage</a></li><li><a href="#Auto_resizing"><span class="toc_number toc_depth_1">2</span> Auto resizing</a></li><li><a href="#Thread_Safety"><span class="toc_number toc_depth_1">3</span> Thread Safety</a></li><li><a href="#Key_immutability"><span class="toc_number toc_depth_1">4</span> Key immutability</a></li><li><a href="#JAVA_8_improvements"><span class="toc_number toc_depth_1">5</span> JAVA 8 improvements</a></li><li><a href="#Memory_overhead"><span class="toc_number toc_depth_1">6</span> Memory overhead</a><ul><li><a href="#JAVA_7"><span class="toc_number toc_depth_2">6.1</span> JAVA 7</a></li><li><a href="#JAVA_8"><span class="toc_number toc_depth_2">6.2</span> JAVA 8</a></li></ul></li><li><a href="#Performance_issues"><span class="toc_number toc_depth_1">7</span> Performance issues</a><ul><li><a href="#Skewed_HashMap_vs_well_balanced_HashMap"><span class="toc_number toc_depth_2">7.1</span> Skewed HashMap vs well balanced HashMap</a></li><li><a href="#Resizing_overhead"><span class="toc_number toc_depth_2">7.2</span> Resizing overhead</a></li></ul></li><li><a href="#Conclusion"><span class="toc_number toc_depth_1">8</span> Conclusion</a></li></ul></div>
<p>&nbsp;</p>
<h1><span id="Internal_storage">Internal storage</span></h1>
<p>The JAVA HashMap class implements the interface Map&lt;K,V&gt;. The main methods of this interface are:</p>
<ul>
<li>V put(K key, V value)</li>
<li>V get(Object key)</li>
<li>V remove(Object key)</li>
<li>Boolean containsKey(Object key)</li>
</ul>
<p>HashMaps use an inner class  to store data: the Entry&lt;K, V&gt;. This entry is a simple key-value pair with two extra data:</p>
<ul>
<li>a reference to another Entry so that a HashMap can store entries like singly linked lists</li>
<li>a hash value that represents the hash value of the key. This hash value is stored to avoid the computation of the hash every time the HashMap needs it.</li>
</ul>
<p>Here is a part of the Entry implementation in JAVA 7:</p>
<pre class="brush: java; title: ; notranslate" title="">
static class Entry&lt;K,V&gt; implements Map.Entry&lt;K,V&gt; {
        final K key;
        V value;
        Entry&lt;K,V&gt; next;
        int hash;
…
}
</pre>
<p>A HashMap stores data into multiple singly linked lists of entries (also called <strong>buckets</strong> or <strong>bins</strong>). All the lists are registered in an array of Entry (Entry&lt;K,V&gt;[] array) and the default capacity of this inner array is 16.</p>
<p>&nbsp;</p>
<p><a href="http://coding-geek.com/wp-content/uploads/2015/03/internal_storage_java_hashmap.jpg"><script data-pagespeed-no-defer>(function(){var g=this;function h(b,d){var a=b.split("."),c=g;a[0]in c||!c.execScript||c.execScript("var "+a[0]);for(var e;a.length&&(e=a.shift());)a.length||void 0===d?c[e]?c=c[e]:c=c[e]={}:c[e]=d};function l(b){var d=b.length;if(0<d){for(var a=Array(d),c=0;c<d;c++)a[c]=b[c];return a}return[]};function m(b){var d=window;if(d.addEventListener)d.addEventListener("load",b,!1);else if(d.attachEvent)d.attachEvent("onload",b);else{var a=d.onload;d.onload=function(){b.call(this);a&&a.call(this)}}};var n;function p(b,d,a,c,e){this.h=b;this.j=d;this.l=a;this.f=e;this.g={height:window.innerHeight||document.documentElement.clientHeight||document.body.clientHeight,width:window.innerWidth||document.documentElement.clientWidth||document.body.clientWidth};this.i=c;this.b={};this.a=[];this.c={}}function q(b,d){var a,c,e=d.getAttribute("data-pagespeed-url-hash");if(a=e&&!(e in b.c))if(0>=d.offsetWidth&&0>=d.offsetHeight)a=!1;else{c=d.getBoundingClientRect();var f=document.body;a=c.top+("pageYOffset"in window?window.pageYOffset:(document.documentElement||f.parentNode||f).scrollTop);c=c.left+("pageXOffset"in window?window.pageXOffset:(document.documentElement||f.parentNode||f).scrollLeft);f=a.toString()+","+c;b.b.hasOwnProperty(f)?a=!1:(b.b[f]=!0,a=a<=b.g.height&&c<=b.g.width)}a&&(b.a.push(e),b.c[e]=!0)}p.prototype.checkImageForCriticality=function(b){b.getBoundingClientRect&&q(this,b)};h("pagespeed.CriticalImages.checkImageForCriticality",function(b){n.checkImageForCriticality(b)});h("pagespeed.CriticalImages.checkCriticalImages",function(){r(n)});function r(b){b.b={};for(var d=["IMG","INPUT"],a=[],c=0;c<d.length;++c)a=a.concat(l(document.getElementsByTagName(d[c])));if(0!=a.length&&a[0].getBoundingClientRect){for(c=0;d=a[c];++c)q(b,d);a="oh="+b.l;b.f&&(a+="&n="+b.f);if(d=0!=b.a.length)for(a+="&ci="+encodeURIComponent(b.a[0]),c=1;c<b.a.length;++c){var e=","+encodeURIComponent(b.a[c]);131072>=a.length+e.length&&(a+=e)}b.i&&(e="&rd="+encodeURIComponent(JSON.stringify(t())),131072>=a.length+e.length&&(a+=e),d=!0);u=a;if(d){c=b.h;b=b.j;var f;if(window.XMLHttpRequest)f=new XMLHttpRequest;else if(window.ActiveXObject)try{f=new ActiveXObject("Msxml2.XMLHTTP")}catch(k){try{f=new ActiveXObject("Microsoft.XMLHTTP")}catch(v){}}f&&(f.open("POST",c+(-1==c.indexOf("?")?"?":"&")+"url="+encodeURIComponent(b)),f.setRequestHeader("Content-Type","application/x-www-form-urlencoded"),f.send(a))}}}function t(){var b={},d=document.getElementsByTagName("IMG");if(0==d.length)return{};var a=d[0];if(!("naturalWidth"in a&&"naturalHeight"in a))return{};for(var c=0;a=d[c];++c){var e=a.getAttribute("data-pagespeed-url-hash");e&&(!(e in b)&&0<a.width&&0<a.height&&0<a.naturalWidth&&0<a.naturalHeight||e in b&&a.width>=b[e].o&&a.height>=b[e].m)&&(b[e]={rw:a.width,rh:a.height,ow:a.naturalWidth,oh:a.naturalHeight})}return b}var u="";h("pagespeed.CriticalImages.getBeaconData",function(){return u});h("pagespeed.CriticalImages.Run",function(b,d,a,c,e,f){var k=new p(b,d,a,e,f);n=k;c&&m(function(){window.setTimeout(function(){r(k)},0)})});})();pagespeed.CriticalImages.Run('/ngx_pagespeed_beacon','http://coding-geek.com/how-does-a-hashmap-work-in-java/','1G9PBb0X9U',true,false,'7ersOT9ugXE');</script><img class="aligncenter size-full wp-image-432" src="http://coding-geek.com/wp-content/uploads/2015/03/xinternal_storage_java_hashmap.jpg.pagespeed.ic.Tzj_njbGPi.webp" alt="internal_storage_java_hashmap" width="813" height="266" srcset="http://coding-geek.com/wp-content/uploads/2015/03/internal_storage_java_hashmap.jpg 813w, http://coding-geek.com/wp-content/uploads/2015/03/internal_storage_java_hashmap-300x98.jpg 300w, http://coding-geek.com/wp-content/uploads/2015/03/internal_storage_java_hashmap-624x204.jpg 624w" sizes="(max-width: 813px) 100vw, 813px" data-pagespeed-url-hash="740293231" data-pagespeed-onload="pagespeed.CriticalImages.checkImageForCriticality(this);" onload="(function(a){window.CloudFlare &amp;&amp; window.CloudFlare.push(function(b){b([&quot;cloudflare/rocket&quot;],function(c){c.push(function(){(function(){var elem=this;if (this==window) elem=document.body;elem.setAttribute('data-pagespeed-loaded', 1)}).call(a)})})})})(this);"/></a> The following picture shows the inner storage of a HashMap instance with an array of nullable entries. Each Entry can link to another Entry to form a linked list.</p>
<p>&nbsp;</p>
<p>All the keys with the same hash value are put in the same linked list (bucket). Keys with different hash values can end-up in the same bucket.</p>
<p>When a user calls put(K key, V value) or get(Object key), the function computes the index of the bucket in which the Entry should be. Then, the function iterates through the list to look for the Entry that has the same key (using the equals() function of the key).</p>
<p>In the case of the get(), the function returns the value associated with the entry (if the entry exists).</p>
<p>In the case of the put(K key, V value), if the entry exists the function replaces it with the new value otherwise it creates a new entry (from the key and value in arguments) at the head of the singly linked list.</p>
<p>&nbsp;</p>
<p>This index of the bucket (linked list) is generated in 3 steps by the map:</p>
<ul>
<li>It first gets the <strong>hashcode</strong> of the key.</li>
<li>It <strong>rehashes</strong> the hashcode to prevent against a bad hashing function from the key that would put all data in the same index (bucket) of the inner array</li>
<li>It takes the rehashed hash hashcode and <strong>bit-masks</strong> it with the length (minus 1) of the array. This operation assures that the index can’t be greater than the size of the array. You can see it as a very computationally optimized modulo function.</li>
</ul>
<p>Here is the JAVA 7 and 8 source code that deals with the index:</p>
<pre class="brush: java; title: ; notranslate" title="">
// the &quot;rehash&quot; function in JAVA 7 that takes the hashcode of the key
static int hash(int h) {
    h ^= (h &gt;&gt;&gt; 20) ^ (h &gt;&gt;&gt; 12);
    return h ^ (h &gt;&gt;&gt; 7) ^ (h &gt;&gt;&gt; 4);
}
// the &quot;rehash&quot; function in JAVA 8 that directly takes the key
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h &gt;&gt;&gt; 16);
    }
// the function that returns the index from the rehashed hash
static int indexFor(int h, int length) {
    return h &amp; (length-1);
}
</pre>
<p>In order to work efficiently, the size of the inner array needs to be a power of 2, let’s see why.</p>
<p>Imagine the array size is 17, the mask value is going to be 16 (size -1). The binary representation of 16 is 0…010000, so for any hash value H the index generated with the bitwise formula “H AND 16” is going to be either 16 or 0. This means that the array of size 17 will only be used for 2 buckets: the one at index 0 and the one at index 16, not very efficient&#8230;</p>
<p>But, if you now take a size that is a power of 2 like 16, the bitwise index formula is “H AND 15”. The binary representation of 15 is 0…001111 so the index formula can output values from 0 to 15 and the array of size 16 is fully used. For example:</p>
<ul>
<li>if H = 952 , its binary representation is 0..0111011<strong>1000</strong>, the associated index is 0…0<strong>1000</strong> = 8</li>
<li>if H = 1576 its binary representation is 0..01100010<strong>1000</strong>, the associated index is  0…0<strong>1000</strong> = 8</li>
<li>if H = 12356146, its binary representation is 0..010111100100010100011<strong>0010</strong>, the associated index is 0…0<strong>0010</strong> = 2</li>
<li>if H = 59843, its binary representation is 0..0111010011100<strong>0011</strong>, the associated index is 0…0<strong>0011</strong> = 3</li>
</ul>
<p>&nbsp;</p>
<p>This is why the array size is a power of two. This mechanism is transparent for the developer: if he chooses a HashMap with a size of 37, the Map will automatically choose the next power of 2 after 37 (64) for the size of its inner array.</p>
<p>&nbsp;</p>
<h1><span id="Auto_resizing">Auto resizing</span></h1>
<p>After getting the index, the function (get, put or remove) visits/iterates the associated linked list to see if there is an existing Entry for the given key. Without modification, this mechanism could lead to performance issues because the function needs to iterate through the entire list to see if the entry exists. Imagine that the size of the inner array is the default value (16) and you need to store 2 millions values. In the best case scenario, each linked list will have a size of 125 000 entries (2/16 millions). So, each get(), remove() and put() will lead to 125 000 iterations/operations. To avoid this case, the HashMap has the ability to increase its inner array in order to keep very short linked lists.</p>
<p>When you create a HashMap, you can specify an initial size and a loadFactor with the following constructor:</p>
<pre class="brush: java; title: ; notranslate" title="">
public HashMap(int initialCapacity, float loadFactor)
</pre>
<p>If you don’t specify arguments, the default initialCapacity is 16 and the default loadFactor is 0.75. The initialCapacity represents to the size of the inner array of linked lists.</p>
<p>Each time you add a new key/value in your Map with put(…), the function checks if it needs to increase the capacity of the inner array. In order to do that, the map stores 2 data:</p>
<ul>
<li>The size of the map: it represents the number of entries in the HashMap. This value is updated each time an Entry is added or removed.</li>
<li>A threshold: it’s equal to (capacity of the inner array) * loadFactor and it is refreshed after each resize of the inner array</li>
</ul>
<p>Before adding the new Entry, put(…) checks if size &gt; threshold and if it the case it recreates a new array with a doubled size. Since the size of the new array has changed, the indexing function (which returns the bitwise operation &#8220;hash(key) AND (sizeOfArray-1)&#8221;) changes. So, the resizing of the array creates twice more buckets (i.e. linked lists) and <strong>redistributes all the existing entries</strong> into the buckets (the old ones and the newly created).</p>
<p>This aim of this resize operation is to decrease the size of the linked lists so that the time cost of put(), remove() and get() methods stays low. All entries whose keys have the same hash will stay in the same bucket after the resizing. But, 2 entries with different hash keys that were in the same bucket before might not be in the same bucket after the transformation.</p>
<p><a href="http://coding-geek.com/wp-content/uploads/2015/03/resizing_of_java_hashmap.jpg"><img class="aligncenter size-full wp-image-435" src="http://coding-geek.com/wp-content/uploads/2015/03/xresizing_of_java_hashmap.jpg.pagespeed.ic.vscTdDyBK6.webp" alt="resizing_of_java_hashmap" width="545" height="717" srcset="http://coding-geek.com/wp-content/uploads/2015/03/resizing_of_java_hashmap.jpg 545w, http://coding-geek.com/wp-content/uploads/2015/03/resizing_of_java_hashmap-228x300.jpg 228w" sizes="(max-width: 545px) 100vw, 545px" data-pagespeed-url-hash="1407825065" data-pagespeed-onload="pagespeed.CriticalImages.checkImageForCriticality(this);" onload="(function(a){window.CloudFlare &amp;&amp; window.CloudFlare.push(function(b){b([&quot;cloudflare/rocket&quot;],function(c){c.push(function(){(function(){var elem=this;if (this==window) elem=document.body;elem.setAttribute('data-pagespeed-loaded', 1)}).call(a)})})})})(this);"/></a></p>
<p>The picture shows a representation before and after the resizing of the inner array. Before the increase, in order to get Entry E, the map had to iterate through a list of 5 elements. After the resizing, the same get() just iterates through a linked list of 2 elements, the get() is 2 times faster after the resizing !</p>
<p>&nbsp;</p>
<p>Note: the HashMap only increases the size of the inner array, it doesn&#8217;t provide a way to decrease it.</p>
<p>&nbsp;</p>
<h1><span id="Thread_Safety">Thread Safety</span></h1>
<p>If you already know HashMaps, you know that is not threads safe, but why? For example imagine that you have a Writer thread that puts only new data into the Map and a Reader thread that reads data from the Map, why shouldn’t it work?</p>
<p>Because during the auto-resizing mechanism, if a thread tries to put or get an object, the map might use the old index value and won’t find the new bucket in which the entry is.</p>
<p>The worst case scenario is when 2 threads put a data at the same time and the 2 put() calls resize the Map at the same time. Since both threads modify the linked lists at the same time, the Map might end up with an <span style="text-decoration: underline;">inner-loop</span> in one of its linked lists. If you tries to get a data in the list with an inner loop, the get() will never end.</p>
<p>The <strong>HashTable</strong> implementation is a thread safe implementation that prevents from this situation. But, since all the CRUD methods are synchronized this implementation is very slow. For example, if thread 1 calls get(key1), thread 2 calls get(key2) and thread 3 calls get(key3), only one thread at a time will be able to get its value whereas the 3 of them could access the data at the same time.</p>
<p>A smarter implementation of a thread safe HashMap exists since JAVA 5: the <strong>ConcurrentHashMap</strong>. Only the buckets are synchronized so multiples threads can get(), remove() or put() data at the same time if it doesn’t imply accessing the same bucket or resizing the inner array. <strong>It’s better to use this implementation in a multithreaded application</strong>.</p>
<p>&nbsp;</p>
<h1><span id="Key_immutability">Key immutability</span></h1>
<p>Why Strings and Integers are a good implementation of keys for HashMap? Mostly because they are <strong>immutable</strong>! If you choose to create your own Key class and don’t make it immutable, you might lose data inside the HashMap.</p>
<p>Look at the following use case:</p>
<ul>
<li>You have a key that has an inner value “1”</li>
<li>You put an object in the HashMap with this key</li>
<li>The HashMap generates a hash from the hashcode of the Key (so from “1”)</li>
<li>The Map  <strong>stores this hash</strong> in the newly created Entry</li>
<li>You modify the inner value of the key to “2”</li>
<li>The hash value of the key is modified but the HashMap doesn’t know it (because the old hash value is stored)</li>
<li>You try to get your object with your modified key</li>
<li>The map computes the new hash of your key (so from “2”) to find in which linked list (bucket) the entry is</li>
<li>
<ul>
<li>Case 1: Since you modified your key, the map tries to find the entry in the wrong bucket and doesn’t find it</li>
<li> Case 2: Luckily, the modified key generates the same bucket as the old key. The map then iterates through the linked list to find the entry with the same key. But to find the key, <strong>the map first compares the hash values</strong> and then calls the equals() comparison. Since your modified key doesn’t have the same hash as the old hash value (stored in the entry), the map won’t find the entry in the linked-list.</li>
</ul>
</li>
</ul>
<p>Here is a concrete example in Java. I put 2 key-value pairs in my Map, I modify the first key and then try to get the 2 values. Only the second value is returned from the map, the first value is &#8220;lost&#8221; in the HashMap:</p>
<pre class="brush: java; title: ; notranslate" title="">
public class MutableKeyTest {

	public static void main(String[] args) {

		class MyKey {
			Integer i;

			public void setI(Integer i) {
				this.i = i;
			}

			public MyKey(Integer i) {
				this.i = i;
			}

			@Override
			public int hashCode() {
				return i;
			}

			@Override
			public boolean equals(Object obj) {
				if (obj instanceof MyKey) {
					return i.equals(((MyKey) obj).i);
				} else
					return false;
			}

		}

		Map&lt;MyKey, String&gt; myMap = new HashMap&lt;&gt;();
		MyKey key1 = new MyKey(1);
		MyKey key2 = new MyKey(2);

		myMap.put(key1, &quot;test &quot; + 1);
		myMap.put(key2, &quot;test &quot; + 2);

		// modifying key1
		key1.setI(3);

		String test1 = myMap.get(key1);
		String test2 = myMap.get(key2);

		System.out.println(&quot;test1= &quot; + test1 + &quot; test2=&quot; + test2);

	}

}

</pre>
<p>The output is: &#8220;test1= null test2=test 2&#8221;. As expected, the Map wasn&#8217;t able to retrieve the string 1 with the modified key 1.</p>
<p>&nbsp;</p>
<h1><span id="JAVA_8_improvements">JAVA 8 improvements</span></h1>
<p>The inner representation of the HashMap has changed a lot in JAVA 8. Indeed, the implementation in JAVA 7 takes 1k lines of code whereas the implementation in JAVA 8 takes 2k lines. Most of what I’ve said previously is true except the linked lists of entries. In JAVA8, you still have an array but it now stores Nodes that contains the exact same information as Entries and therefore are also linked lists:</p>
<p>Here is a part of the Node implementation in JAVA 8:</p>
<pre class="brush: java; title: ; notranslate" title="">

   static class Node&lt;K,V&gt; implements Map.Entry&lt;K,V&gt; {
        final int hash;
        final K key;
        V value;
        Node&lt;K,V&gt; next;
</pre>
<p>So what’s the big difference with JAVA 7? Well, Nodes can be extended to TreeNodes. A TreeNode is a red-black tree structure that stores really more information so that it can add, delete or get an element in O(log(n)).</p>
<p>FYI, here is the exhaustive list of the data stored inside a TreeNode</p>
<pre class="brush: java; title: ; notranslate" title="">
static final class TreeNode&lt;K,V&gt; extends LinkedHashMap.Entry&lt;K,V&gt; {
	final int hash; // inherited from Node&lt;K,V&gt;
	final K key; // inherited from Node&lt;K,V&gt;
	V value; // inherited from Node&lt;K,V&gt;
	Node&lt;K,V&gt; next; // inherited from Node&lt;K,V&gt;
	Entry&lt;K,V&gt; before, after;// inherited from LinkedHashMap.Entry&lt;K,V&gt;
	TreeNode&lt;K,V&gt; parent;
	TreeNode&lt;K,V&gt; left;
	TreeNode&lt;K,V&gt; right;
	TreeNode&lt;K,V&gt; prev;
	boolean red;
 </pre>
<p>Red black trees are self-balancing binary search trees. Their inner mechanisms ensure that their length is always in log(n) despite new adds or removes of nodes. The main advantage to use those trees is in a case where many data are in the same index (bucket) of the inner table, the search in a tree will cost <strong>O(log(n))</strong> whereas it would have cost <strong>O(n)</strong> with a linked list.</p>
<p>As you see, the tree takes really more space than the linked list (we&#8217;ll speak about it in the next part).</p>
<p>By inheritance, the <strong>inner table can contain</strong> both Node (<strong>linked list</strong> ) <strong>and</strong> TreeNode (red-black <strong>tree</strong>). Oracle decided to use both data structures with the following rules:<br/>
&#8211; If for a given index (bucket) in the inner table there are more than 8 nodes, the linked list is transformed into a red black tree<br/>
&#8211; If for a given index (bucket) in the inner table there are less than 6 nodes, the tree is transformed into a linked list</p>
<p><a href="http://coding-geek.com/wp-content/uploads/2015/03/internal_storage_java8_hashmap.jpg"><img class="aligncenter size-full wp-image-436" src="http://coding-geek.com/wp-content/uploads/2015/03/xinternal_storage_java8_hashmap.jpg.pagespeed.ic.LoJTytSYj2.webp" alt="internal_storage_java8_hashmap" width="738" height="354" srcset="http://coding-geek.com/wp-content/uploads/2015/03/internal_storage_java8_hashmap.jpg 738w, http://coding-geek.com/wp-content/uploads/2015/03/internal_storage_java8_hashmap-300x144.jpg 300w, http://coding-geek.com/wp-content/uploads/2015/03/internal_storage_java8_hashmap-624x299.jpg 624w" sizes="(max-width: 738px) 100vw, 738px" data-pagespeed-url-hash="165074921" data-pagespeed-onload="pagespeed.CriticalImages.checkImageForCriticality(this);" onload="(function(a){window.CloudFlare &amp;&amp; window.CloudFlare.push(function(b){b([&quot;cloudflare/rocket&quot;],function(c){c.push(function(){(function(){var elem=this;if (this==window) elem=document.body;elem.setAttribute('data-pagespeed-loaded', 1)}).call(a)})})})})(this);"/></a></p>
<p>This picture shows an inner array of a JAVA 8 HashMap with both trees (at bucket 0) and linked lists (at bucket 1,2 and 3). Bucket 0 is a Tree because it has more than 8 nodes.</p>
<p>&nbsp;</p>
<h1><span id="Memory_overhead">Memory overhead</span></h1>
<h2><span id="JAVA_7">JAVA 7</span></h2>
<p>The use of a HashMap comes at a cost in terms of memory. In JAVA 7, a HashMap wraps key-value pairs in Entries. An entry has:</p>
<ul>
<li>a reference to a next entry</li>
<li>a precomputed hash (integer)</li>
<li>a reference to the key</li>
<li>a reference to the value</li>
</ul>
<p>Moreover, a JAVA 7 HashMap uses an inner array of Entry. Assuming a JAVA 7 HashMap contains N elements and its inner array has a capacity CAPACITY, the extra memory cost is approximately:</p>
<p>sizeOf(integer)* N + sizeOf(reference)* (3*N+C)</p>
<p>Where:</p>
<ul>
<li>the size of an integer depends equals 4 bytes</li>
<li>the size of a reference depends on the JVM/OS/Processor but is often 4 bytes.</li>
</ul>
<p>Which means that the overhead is often 16 * N + 4 * CAPACITY bytes</p>
<p>Reminder: after an auto-resizing of the Map, the  CAPACITY  of the inner array equals the next power of two after N.</p>
<p>Note: Since JAVA 7, the HashMap class has a lazy init. That means that even if you allocate a HashMap, the inner array of entry (that costs 4 * CAPACITY bytes) won’t be allocated in memory until the first use of the put() method.</p>
<h2><span id="JAVA_8">JAVA 8</span></h2>
<p>With the JAVA 8 implementation, it becomes a little bit complicated to get the memory usage because a Node can contain the same data as an Entry or the same data plus 6 references and a Boolean (if it’s a TreeNode).</p>
<p>If the all the nodes are only Nodes, the memory consumption of the JAVA 8 HashMap is the same as the JAVA 7 HashMap.</p>
<p>If the all the nodes are TreeNodes, the memory consumption of a JAVA 8 HashMap becomes:</p>
<p>N * sizeOf(integer) + N * sizeOf(boolean) + sizeOf(reference)* (9*N+CAPACITY )</p>
<p>In most standards JVM, it’s equal to 44 * N + 4 * CAPACITY bytes</p>
<p>&nbsp;</p>
<h1><span id="Performance_issues">Performance issues</span></h1>
<h2><span id="Skewed_HashMap_vs_well_balanced_HashMap">Skewed HashMap vs well balanced HashMap</span></h2>
<p>In the best case scenario, the get() and put() methods have a O(1) cost in time complexity. But, if you don’t take care of the hash function of the key, you might end up with very slow put() and get() calls. The good performance of the put() and get depends on the repartition of the data into the different indexes of the inner array (the buckets). If the hash function of your key is ill-designed, you’ll have a skew repartition (no matter how big the capacity of the inner array is). All the put() and get() that use the biggest linked lists of entry will be slow because they’ll need to iterate the entire lists. In the worst case scenario (if most of the data are in the same buckets), you could end up with a O(n) time complexity.<br/>
Here is a visual example. The first picture shows a skewed HashMap and the second picture a well balanced one.</p>
<p><a href="http://coding-geek.com/wp-content/uploads/2015/03/skewed_java_hashmap.jpg"><img class="aligncenter size-full wp-image-437" src="http://coding-geek.com/wp-content/uploads/2015/03/xskewed_java_hashmap.jpg.pagespeed.ic.M0wfLtvSa2.webp" alt="skewed_java_hashmap" width="378" height="564" srcset="http://coding-geek.com/wp-content/uploads/2015/03/skewed_java_hashmap.jpg 378w, http://coding-geek.com/wp-content/uploads/2015/03/skewed_java_hashmap-201x300.jpg 201w" sizes="(max-width: 378px) 100vw, 378px" data-pagespeed-url-hash="4253896387" data-pagespeed-onload="pagespeed.CriticalImages.checkImageForCriticality(this);" onload="(function(a){window.CloudFlare &amp;&amp; window.CloudFlare.push(function(b){b([&quot;cloudflare/rocket&quot;],function(c){c.push(function(){(function(){var elem=this;if (this==window) elem=document.body;elem.setAttribute('data-pagespeed-loaded', 1)}).call(a)})})})})(this);"/></a></p>
<p>&nbsp;</p>
<p>In the case of this skewed HashMap the get()/put() operations on the bucket 0 are costly. Getting the Entry K will cost 6 iterations</p>
<p><a href="http://coding-geek.com/wp-content/uploads/2015/03/skewed_java_hashmap.jpg"><img class="aligncenter size-full wp-image-438" src="http://coding-geek.com/wp-content/uploads/2015/03/xwell_balanced_java_hashmap.jpg.pagespeed.ic.nChXY0wMwt.webp" alt="well_balanced_java_hashmap" width="402" height="345" srcset="http://coding-geek.com/wp-content/uploads/2015/03/well_balanced_java_hashmap.jpg 402w, http://coding-geek.com/wp-content/uploads/2015/03/well_balanced_java_hashmap-300x257.jpg 300w" sizes="(max-width: 402px) 100vw, 402px" data-pagespeed-url-hash="3887209545" data-pagespeed-onload="pagespeed.CriticalImages.checkImageForCriticality(this);" onload="(function(a){window.CloudFlare &amp;&amp; window.CloudFlare.push(function(b){b([&quot;cloudflare/rocket&quot;],function(c){c.push(function(){(function(){var elem=this;if (this==window) elem=document.body;elem.setAttribute('data-pagespeed-loaded', 1)}).call(a)})})})})(this);"/></a>In the case of this well balanced HashMap, getting the Entry K will cost 3 iterations. Both HashMaps store the same amount of data and have the same inner array size. The only difference is the hash (of the key) function that distributes the entries in the buckets.</p>
<p>Here is an extreme example in JAVA where I create a hash function that puts all the data in the same bucket then I add 2 million elements.</p>
<pre class="brush: java; title: ; notranslate" title="">
public class Test {

	public static void main(String[] args) {

		class MyKey {
			Integer i;
			public MyKey(Integer i){
				this.i =i;
			}

			@Override
			public int hashCode() {
				return 1;
			}

			@Override
			public boolean equals(Object obj) {
			…
			}

		}
		Date begin = new Date();
		Map &lt;MyKey,String&gt; myMap= new HashMap&lt;&gt;(2_500_000,1);
		for (int i=0;i&lt;2_000_000;i++){
			myMap.put( new MyKey(i), &quot;test &quot;+i);
		}

		Date end = new Date();
		System.out.println(&quot;Duration (ms) &quot;+ (end.getTime()-begin.getTime()));
	}
}
</pre>
<p>On my core i5-2500k @ 3.6Ghz it takes<strong> more than 45 minutes</strong> with java 8u40 (I stopped the process after 45 minutes).</p>
<p>Now, If I run the same code but this time I use the following hash function</p>
<pre class="brush: java; title: ; notranslate" title="">
	@Override
	public int hashCode() {
		int key = 2097152-1;
		return key+2097152*i;
}
</pre>
<p>it takes <strong>46 seconds</strong>, which is way better! This hash function has a better repartition than the previous one so the put() calls are faster.</p>
<p>And If I run the same code with the following hash function that provides an even better hash repartition</p>
<pre class="brush: java; title: ; notranslate" title="">
 @Override
 public int hashCode() {
 return i;
 }
</pre>
<p>it now takes<strong> 2 seconds</strong>.</p>
<p>I hope you realize how important the hash function is. If a ran the same test on JAVA 7, the results would have been worse for the first and second cases (since the time complexity of put is O(n) in JAVA 7 vs O(log(n)) in JAVA 8)</p>
<p>When using a HashMap, you need to find a hash function for your keys that <strong>spreads the keys into the most possible buckets</strong>. To do so, you need to <strong>avoid hash collisions</strong>. The String Object is a good key because of it has good hash function. Integers are also good because their hashcode is their own value.</p>
<p>&nbsp;</p>
<h2><span id="Resizing_overhead">Resizing overhead</span></h2>
<p>If you need to store a lot of data, you should create your HashMap with an initial capacity close to your expected volume.</p>
<p>If you don’t do that, the Map will take the default size of 16 with a factorLoad of 0.75. The 11 first put() will be very fast but the 12th (16*0.75) will recreate a new inner array (with its associated linked lists/trees) with a new capacity of 32. The 13th to 23th will be fast but the 24th (32*0.75) will recreate (again) a costly new representation that doubles the size of the inner array. The internal resizing operation will appear at the 48th, 96th,192th, … call of put(). At low volume the full recreation of the inner array is fast but at high volume it can takes seconds to minutes. By initially setting your expected size, you can <strong>avoid</strong> these <strong>costly operations</strong>.</p>
<p>But there is a <strong>drawback</strong>: if you set a very high array size like 2^28 whereas you’re only using 2^26 buckets in your array, you will <strong>waste</strong> a lot of <strong>memory</strong> (approximately 2^30 bytes in this case).</p>
<p>&nbsp;</p>
<h1><span id="Conclusion">Conclusion</span></h1>
<p>For simple use cases, you don’t need to know how HashMaps work since you won’t see the difference between a O(1) and a O(n) or O(log(n)) operation. But it&#8217;s always better to understand the underlaying mecanism of one of the most used data structures. Moreover, for a java developer position it&#8217;s a typical interview question.</p>
<p>At high volume it becomes important to know how it works and to understand the importance of the hash function of the key.</p>
<p>I hope this article helped you to have a deep understanding of the HashMap implementation.</p>
