```
                  ___           ___     
      ___        /__/\         /  /\    
     /  /\      _\_ \:\       /  /::\   
    /  /:/     /__/\ \:\     /  /:/\:\  
   /  /:/     _\_ \:\ \:\   /  /:/  \:\ 
  /  /::\    /__/\ \:\ \:\ /__/:/ \__\:\
 /__/:/\:\   \  \:\ \:\/:/ \  \:\ /  /:/
 \__\/  \:\   \  \:\ \::/   \  \:\  /:/ 
      \  \:\   \  \:\/:/     \  \:\/:/  
       \__\/    \  \::/       \  \::/   
                 \__\/         \__\/    
```

# natas2 → natas3

**Goal:** find whatever's exposed beyond the page itself.

## What I did

Viewed the page source and noticed an image referenced from a `/files/` path — meaning there's a whole directory being served, not just the one image. Browsed to `/files/` directly and found `users.txt` sitting there, world-readable.

```
curl -u natas2:vsDOxoXyq3wckCP1ZmTZ71ngIA606odB \
  http://natas2.natas.labs.overthewire.org/files/users.txt
```

## Takeaway

A single referenced asset can reveal an entire exposed directory. Once you see one file path, it's worth checking what else lives in that same directory before moving on.

**Password for natas3:** `K30JrSRHzjxq3paUQuwozY4MNvmNFyhI`
