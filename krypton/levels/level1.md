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

# Level 1 → 2

**Goal:** decode a ROT13-encoded password to log into krypton2.

## What I did

Raw data:

```
YRIRY GJB CNFFJBEQ EBGGRA
```

```
echo "YRIRY GJB CNFFJBEQ EBGGRA" | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

Decoded to `LEVEL TWO PASSWORD ROTTEN`.

## Takeaway

Same technique as Bandit's ROT13 level — nice to see the exact same command reused across two different wargames. ROT13 is easy to spot once you've seen it once: readable-looking text that's just... wrong.
