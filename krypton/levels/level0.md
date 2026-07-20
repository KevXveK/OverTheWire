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

# Level 0 → 1

**Goal:** decode a base64-encoded password to log into krypton1.

## What I did

Ciphertext:

```
S1JZUFRPTklTR1JFQVQ=
```

```
echo "S1JZUFRPTklTR1JFQVQ=" | base64 -d
```

Decoded to `KRYPTONISGREAT`.

## Takeaway

Same as Bandit's base64 level — recognizing the `==`/`=` padding and character set on sight is enough to know "this is base64" before even trying to decode it.
