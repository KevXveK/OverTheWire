```
      ___           ___           ___           ___     
     /  /\         /  /\         /  /\         /  /\    
    /  /::|       /  /:/_       /  /::\       /  /::\   
   /  /:/:|      /  /:/ /\     /  /:/\:\     /  /:/\:\  
  /  /:/|:|__   /  /:/ /:/_   /  /:/~/:/    /  /:/  \:\ 
 /__/:/ |:| /\ /__/:/ /:/ /\ /__/:/ /:/___ /__/:/ \__\:\
 \__\/  |:|/:/ \  \:\/:/ /:/ \  \:\/:::::/ \  \:\ /  /:/
     |  |:/:/   \  \::/ /:/   \  \::/~~~~   \  \:\  /:/ 
     |  |::/     \  \:\/:/     \  \:\        \  \:\/:/  
     |  |:/       \  \::/       \  \:\        \  \::/   
     |__|/         \__\/         \__\/         \__\/    
```

# natas0 → natas1

**Goal:** the password for natas1 is hidden somewhere in natas0's page.

## What I did

Right-click "view source" (or `Ctrl+U`) on the natas0 page. The password was sitting in an HTML comment in the page source — nothing hidden beyond that.

## Takeaway

Step one for any web target, always: read the page source before doing anything else. Comments left in shipped HTML are a surprisingly common leak.

**Password for natas1:** `scfWG6qNEIdzqVyfRwEGXyNUfFZkZeQ7`
