```
      ___           ___           ___     
     /  /\         /__/\         /  /\    
    /  /::\        \  \:\       /  /:/_   
   /  /:/\:\        \  \:\     /  /:/ /\  
  /  /:/  \:\   _____\__\:\   /  /:/ /:/_ 
 /__/:/ \__\:\ /__/::::::::\ /__/:/ /:/ /\
 \  \:\ /  /:/ \  \:\~~\~~\/ \  \:\/:/ /:/
  \  \:\  /:/   \  \:\  ~~~   \  \::/ /:/ 
   \  \:\/:/     \  \:\        \  \:\/:/  
    \  \::/       \  \:\        \  \::/   
     \__\/         \__\/         \__\/    
```

# natas1 → natas2

**Goal:** same idea as natas0, but this page blocks right-click to stop you viewing source the easy way.

## What I did

Right-click being disabled only stops the context menu, not the browser feature itself. Loaded the page via the `view-source:` prefix directly in the address bar instead:

```
view-source:http://natas1.natas.labs.overthewire.org/
```

Password was in an HTML comment again, same as natas0.

## Takeaway

Client-side restrictions (disabled right-click, disabled dev tools shortcuts) are cosmetic — they block a UI convenience, not the underlying capability. There's basically always another way to get the same content.

**Password for natas2:** `vsDOxoXyq3wckCP1ZmTZ71ngIA606odB`
