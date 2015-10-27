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

# Working
<h1><a id="user-content-getting-started" class="anchor" href="#getting-started" aria-hidden="true"><span class="octicon octicon-link"></span></a>Getting started</h1>

<div class="highlight highlight-source-shell"><pre><span class="pl-c"># Clone the repository</span>
git clone https://github.svc.ice.gecis.io/industrial-cloud-cf/p-redis-deployments/
<span class="pl-c1">cd</span> p-redis-deployments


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


