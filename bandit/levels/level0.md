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

**Goal:** log in with SSH and find the password hidden in a readme file.

## What I did

Connected with the credentials OverTheWire publishes for level 0:

```
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

Once in, just looked around the home directory:

```
ls
cat readme
```

That was it — the password for `bandit1` was sitting in plain text inside `readme`.

## Takeaway

Nothing tricky here, it's really just "can you SSH in and use `ls`/`cat`." Good confidence builder before things get fiddlier.
