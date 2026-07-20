```
                  ___           ___     
      ___        /  /\         /__/\    
     /  /\      /  /:/_        \  \:\   
    /  /:/     /  /:/ /\        \  \:\  
   /  /:/     /  /:/ /:/_   _____\__\:\ 
  /  /::\    /__/:/ /:/ /\ /__/::::::::\
 /__/:/\:\   \  \:\/:/ /:/ \  \:\~~\~~\/
 \__\/  \:\   \  \::/ /:/   \  \:\  ~~~ 
      \  \:\   \  \:\/:/     \  \:\     
       \__\/    \  \::/       \  \:\    
                 \__\/         \__\/    
```

# Level 10 → 11

**Goal:** `data.txt` holds the password encoded as base64.

## What I did

```
base64 -d data.txt
```

`-d` decodes instead of encoding. One command, plain text password out.

## Takeaway

First proper encoding (not encryption) level — good to remember base64 is trivially reversible, it's just a transport-safe format, not security.

**Password for next level:** `dtR173fZKb0RRsDFSGsg2RWnpNVj3qRr`
