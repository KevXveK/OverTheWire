```
                  ___           ___           ___           ___     
      ___        /__/\         /  /\         /  /\         /  /\    
     /  /\       \  \:\       /  /::\       /  /:/_       /  /:/_   
    /  /:/        \__\:\     /  /:/\:\     /  /:/ /\     /  /:/ /\  
   /  /:/     ___ /  /::\   /  /:/~/:/    /  /:/ /:/_   /  /:/ /:/_ 
  /  /::\    /__/\  /:/\:\ /__/:/ /:/___ /__/:/ /:/ /\ /__/:/ /:/ /\
 /__/:/\:\   \  \:\/:/__\/ \  \:\/:::::/ \  \:\/:/ /:/ \  \:\/:/ /:/
 \__\/  \:\   \  \::/       \  \::/~~~~   \  \::/ /:/   \  \::/ /:/ 
      \  \:\   \  \:\        \  \:\        \  \:\/:/     \  \:\/:/  
       \__\/    \  \:\        \  \:\        \  \::/       \  \::/   
                 \__\/         \__\/         \__\/         \__\/    
```

# Level 3 → 4

**Goal:** the password is somewhere inside the `inhere` directory, in a hidden file.

## What I did

```
cd inhere
ls -a
```

Plain `ls` showed nothing, because the file starts with a dot (hidden by convention on Linux). Adding `-a` reveals dotfiles too. Once I saw the actual filename, `cat`'d it directly:

```
cat "...Hiding-From-You"
```

(Quoting again, since the real filename here has dots and dashes that make it worth being careful.)

## Takeaway

`ls -a` is one of those commands you end up running out of habit — hidden files aren't hidden for security, just convention, and they show up constantly once you know to look.

**Password for next level:** `2WmrDFRmJIq3IPxneAaMGhap0pFhF3NJ`
