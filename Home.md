<div class="highlight highlight-source-yaml"><pre><span class="pl-s"><span class="pl-ent">networks:</span></span>
  <span class="pl-s"><span class="pl-ent">orig_key:</span> <span class="pl-s">- name: redis_z1 </span></span>
  <span class="pl-c1"><span class="pl-ent">type:</span> manual</span>
  <span class="pl-s"><span class="pl-ent">subnets:</span></span>
  <span class="pl-s">- <span class="pl-s">range: 10.131.44.0/20</span></span>
  <span class="pl-s">  <span class="pl-s">gateway: 10.131.44.1 </span></span>
  <span class="pl-s">  <span class="pl-s">reserved:</span></span>
  <span class="pl-s"> <span class="pl-ent"># p-redis ephemerals: 10.131.51.2  - 10.131.51.200</span></span>
   <span class="pl-s"><span class="pl-ent"># p-redis static:     10.131.51.201 - 10.131.51.211</span> <span class="pl-s"></span></span>
   <span class="pl-s"><span class="pl-ent"># p-redis ephemerals: 10.131.51.211 - 10.131.51.254</span> <span class="pl-s"></span></span>
  <span class="pl-s"><span class="pl-ent">- 10.131.49.3 - 10.131.52.5</span></span>
  <span class="pl-s"><span class="pl-ent">- 10.131.52.255 - 10.131.65.254</span></span>
  <span class="pl-s"><span class="pl-ent">static:</span></span>
    <span class="pl-s"><span class="pl-ent">- 10.131.51.201 - 10.131.51.211</span></span>
  <span class="pl-s"><span class="pl-ent">dns:</span></span>
   <span class="pl-s"><span class="pl-ent">- 10.128.99.14</span></span>
   <span class="pl-s"><span class="pl-ent">- 10.64.99.15</span></span>
  <span class="pl-s"><span class="pl-ent">cloud_properties:</span></span>
  <span class="pl-s"><span class="pl-ent">  name: PR_BOSHSVC</span></span>
</pre></div>
