```
      ___         ___           ___           ___     
     /  /\       /  /\         /__/\         /  /\    
    /  /:/_     /  /::\        \  \:\       /  /::\   
   /  /:/ /\   /  /:/\:\        \  \:\     /  /:/\:\  
  /  /:/ /:/  /  /:/  \:\   ___  \  \:\   /  /:/~/:/  
 /__/:/ /:/  /__/:/ \__\:\ /__/\  \__\:\ /__/:/ /:/___
 \  \:\/:/   \  \:\ /  /:/ \  \:\ /  /:/ \  \:\/:::::/
  \  \::/     \  \:\  /:/   \  \:\  /:/   \  \::/~~~~ 
   \  \:\      \  \:\/:/     \  \:\/:/     \  \:\     
    \  \:\      \  \::/       \  \::/       \  \:\    
     \__\/       \__\/         \__\/         \__\/    
```

# natas4 → natas5

**Goal:** the page checks where the request "came from" and refuses access unless it looks like you arrived from the right place.

## What I did

The page complains about the `Referer` header not matching what it expects. `curl` lets you set that header directly with `-e`:

```
curl -e "http://natas5.natas.labs.overthewire.org/" \
     "http://natas4.natas.labs.overthewire.org/" \
     -u natas4:JDrPnuZAKyl6MkiqQGFIddrqpvgOASth
```

Spoofing the `Referer` to whatever value the page expected was enough — it's just a header the client sends, nothing enforced server-side beyond checking the string.

## Takeaway

`Referer` (and headers in general) are client-supplied and trivially fakeable — a server trusting one for access control isn't really checking anything. Good level for internalizing that "the browser sent it" doesn't mean "it's trustworthy."

**Password for natas5:** `e4z2Noy3oqwPJUWzJH0dseN67Cn1sy2M`
