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

# Level 2 → 3

**Goal:** the level provides an `/encrypt` executable and a `keyfile.dat`, and running the encrypter against a chosen input produces a Caesar cipher (shift 3) output. Need to work out the plaintext from that.

## What I did

This one needed a scratch area with the right permissions rather than a straight decode, so first learned how to set that up:

```
mktemp -d
cd /tmp/<generated-dir>
ln -s /krypton/krypton2/keyfile.dat keyfile.dat   # symlink so the tool finds it by expected name
chmod 777 .                                        # make sure the tool can write here
/krypton/krypton2/encrypt
```

That produced a ciphertext file. Content:

```
AYCQYPGQCYQW
```

Since I knew this level uses a Caesar shift of 3, decoding meant shifting each letter back 3 places (Z→ the same rotation trick as ROT13, just with a different shift amount):

```
AYCQYPGQCYQW  ->  CAESARISEASY
```

## Takeaway

First level where the answer wasn't "run a known decode command" — had to actually set up a temp working directory, symlink a dependency into it, and fix permissions before the provided tool would even run. Good practice for later challenges where the environment matters as much as the cipher itself.
