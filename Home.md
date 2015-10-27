Welcome to the config wiki!
<div class="highlight highlight-source-yaml"><pre><span class="pl-s"><span class="pl-ent">top:</span></span>
  <span class="pl-s"><span class="pl-ent">orig_key:</span> <span class="pl-s">This is a string attached to a key</span></span>
  <span class="pl-c1"><span class="pl-ent">number:</span> 50</span>
  <span class="pl-s"><span class="pl-ent">array1:</span></span>
  <span class="pl-s">- <span class="pl-s">first element</span></span>
  <span class="pl-s">- <span class="pl-s">second element</span></span>
  <span class="pl-s">- <span class="pl-s">third element</span></span>
  <span class="pl-s"><span class="pl-ent">map:</span></span>
    <span class="pl-s"><span class="pl-ent">key1:</span> <span class="pl-s">v1</span></span>
    <span class="pl-s"><span class="pl-ent">key2:</span> <span class="pl-s">v2</span></span>
    <span class="pl-s"><span class="pl-ent">key3:</span></span>
      <span class="pl-s"><span class="pl-ent">subkey1:</span> <span class="pl-s">vv1</span></span>
      <span class="pl-s"><span class="pl-ent">subkey2:</span> <span class="pl-s">vv2</span></span>
      <span class="pl-s"><span class="pl-ent">subkey3:</span></span>
      <span class="pl-s">- <span class="pl-s">nested element 1</span></span>
      <span class="pl-s">- <span class="pl-s">nested element 2</span></span>

  <span class="pl-c1"><span class="pl-ent">1:</span> 430.0</span>
  <span class="pl-s"><span class="pl-ent">2:</span> <span class="pl-s">this starts as a string</span></span>
  <span class="pl-s"><span class="pl-ent">array2:</span></span>
  <span class="pl-c1">- 1</span>
  <span class="pl-c1">- 2</span>
  <span class="pl-c1">- 3</span>
  <span class="pl-c1">- 4</span>
  <span class="pl-s"><span class="pl-ent">inline_array_merge:</span></span>
  <span class="pl-s">- <span class="pl-s">will be overwritten</span></span>
  <span class="pl-s">- <span class="pl-ent">this:</span> <span class="pl-s">will</span></span>
    <span class="pl-s"><span class="pl-ent">be:</span> <span class="pl-s">merged</span></span></pre></div>