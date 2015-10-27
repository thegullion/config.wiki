# Managing Deployments Using GE Deployment Repos

## Anatomy of a Deployment Repo

     ├── cloudfoundry.yml - configuration specifics for CloudFoundry
     ├── credentials.yml - credentials to be used for cloudfoundry component deployment
     ├── director.yml - bosh director UUID for deployment
     ├── Makefile - TBD
     ├── manifests - 
     │   └── manifest.yml - full manifest file. 
     ├── monitoring.yml - syslog and sensu configurations
     ├── name.yml - name of component being deployed
     ├── networking.yml - network-specific information for component being deployed
     ├── properties.yml - configuration properties for component deployment
     ├── README 
     └── scaling.yml - component scaling configuration 

1 directory, 12 files

## Using Spruce to merge changes 

###Example - network configuration update

‘git pull’  ensures you are working off the most recent commit, 


<div class="highlight highlight-source-yaml"><pre><span class="pl-s"><span class="pl-ent">networks:</span></span>
  <span class="pl-s"><span class="pl-ent">orig_key:</span> <span class="pl-s">- name: redis_z1 </span></span>
  <span class="pl-c1"><span class="pl-ent">type:</span> manual</span>
  <span class="pl-s"><span class="pl-ent">subnets:</span></span>
  <span class="pl-s">- <span class="pl-s">range: 10.131.46.0/20</span></span>
  <span class="pl-s">  <span class="pl-s">gateway: 10.131.46.1 </span></span>
  <span class="pl-s">  <span class="pl-s">reserved:</span></span>
  <span class="pl-s"> <span class="pl-ent"># p-redis ephemerals: 10.131.51.2  - 10.131.51.200</span></span>
   <span class="pl-s"><span class="pl-ent"># p-redis static:     10.131.51.201 - 10.131.51.220</span> <span class="pl-s"></span></span>
   <span class="pl-s"><span class="pl-ent"># p-redis ephemerals: 10.131.51.211 - 10.131.51.254</span> <span class="pl-s"></span></span>
  <span class="pl-s"><span class="pl-ent">- 10.131.48.2 - 10.131.51.10</span></span>
  <span class="pl-s"><span class="pl-ent">- 10.131.51.255 - 10.131.64.254</span></span>
  <span class="pl-s"><span class="pl-ent">static:</span></span>
    <span class="pl-s"><span class="pl-ent">- 10.131.51.201 - 10.131.51.220</span></span>
  <span class="pl-s"><span class="pl-ent">dns:</span></span>
   <span class="pl-s"><span class="pl-ent">- 10.128.99.14</span></span>
   <span class="pl-s"><span class="pl-ent">- 10.64.99.15</span></span>
  <span class="pl-s"><span class="pl-ent">cloud_properties:</span></span>
  <span class="pl-s"><span class="pl-ent">  name: PR_BOSHSVC</span></span>
</pre></div>


<p>I would use <code>spruce</code> like this:</p>

<div class="highlight highlight-source-yaml"><pre>$ spruce merge assets/examples/example.yml assets/examples/example2.yml
<span class="pl-s"><span class="pl-ent">othertop:</span> <span class="pl-s">you can add new top level keys too</span></span>
<span class="pl-s"><span class="pl-ent">top:</span></span>
  <span class="pl-c1"><span class="pl-ent">1:</span> 430</span>
  <span class="pl-s"><span class="pl-ent">2:</span> <span class="pl-s">this starts as a string</span></span>
  <span class="pl-s"><span class="pl-ent">"1":</span> <span class="pl-s">You can change types too</span></span>
  <span class="pl-s"><span class="pl-ent">"2":</span></span>
    <span class="pl-s"><span class="pl-ent">even:</span> <span class="pl-s">drastically</span></span>
    <span class="pl-s"><span class="pl-ent">to:</span> <span class="pl-s">from scalars to maps/lists</span></span>
  <span class="pl-s"><span class="pl-ent">array1:</span></span>
  <span class="pl-s">- <span class="pl-s">prepend this</span></span>
  <span class="pl-s">- <span class="pl-s">first element</span></span>
  <span class="pl-s">- <span class="pl-s">second element</span></span>
  <span class="pl-s">- <span class="pl-s">third element</span></span>
  <span class="pl-s"><span class="pl-ent">array2:</span></span>
  <span class="pl-s">- <span class="pl-s">over</span></span>
  <span class="pl-s">- <span class="pl-s">ridden</span></span>
  <span class="pl-s">- <span class="pl-s">array</span></span>
  <span class="pl-s"><span class="pl-ent">inline_array_merge:</span></span>
  <span class="pl-s">- <span class="pl-s">this has been overwritten</span></span>
  <span class="pl-s">- <span class="pl-ent">this:</span> <span class="pl-s">will</span></span>
    <span class="pl-s"><span class="pl-ent">be:</span> <span class="pl-s">overwritten</span></span>
    <span class="pl-s"><span class="pl-ent">merge:</span> <span class="pl-s">success!</span></span>
  <span class="pl-s"><span class="pl-ent">map:</span></span>
    <span class="pl-s"><span class="pl-ent">key1:</span> <span class="pl-s">replaced key</span></span>
    <span class="pl-s"><span class="pl-ent">key2:</span> <span class="pl-s">null</span></span>
    <span class="pl-s"><span class="pl-ent">key3:</span></span>
      <span class="pl-s"><span class="pl-ent">subkey1:</span> <span class="pl-s">vv1</span></span>
      <span class="pl-s"><span class="pl-ent">subkey2:</span> <span class="pl-s">vv2</span></span>
      <span class="pl-s"><span class="pl-ent">subkey3:</span></span>
      <span class="pl-s">- <span class="pl-s">nested element 1</span></span>
      <span class="pl-s">- <span class="pl-s">nested element 2</span></span>
      <span class="pl-s">- <span class="pl-s">nested element 3</span></span>
    <span class="pl-s"><span class="pl-ent">key4:</span> <span class="pl-s">added key</span></span>
  <span class="pl-s"><span class="pl-ent">new_key:</span> <span class="pl-s">this is added</span></span>
  <span class="pl-c1"><span class="pl-ent">number:</span> 50</span>
  <span class="pl-s"><span class="pl-ent">orig_key:</span> <span class="pl-s">this is replaced</span></span></pre></div>
