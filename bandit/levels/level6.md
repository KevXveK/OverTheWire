```
      ___                       ___     
     /  /\        ___          /__/|    
    /  /:/_      /  /\        |  |:|    
   /  /:/ /\    /  /:/        |  |:|    
  /  /:/ /::\  /__/::\      __|__|:|    
 /__/:/ /:/\:\ \__\/\:\__  /__/::::\____
 \  \:\/:/~/:/    \  \:\/\    ~\~~\::::/
  \  \::/ /:/      \__\::/     |~~|:|~~ 
   \__\/ /:/       /__/:/      |  |:|   
     /__/:/        \__\/       |  |:|   
     \__\/                     |__|/    
```

# Level 6 → 7

**Goal:** the target file is somewhere on the *whole* filesystem this time, not just the home directory — 33 bytes, owned by user `bandit7`, group `bandit6`.

## What I did

Same idea as level 5, plus ownership filters, searched from root:

```
find / -size 33c -user bandit7 -group bandit6 2>/dev/null
```

- `-user` / `-group` — filter by owner and group
- `2>/dev/null` — throws away the wall of "permission denied" noise from directories I can't read

Since I'm dropped into my home dir on login, running this without starting from `/` finds nothing — it has to search the whole tree. Once I had the path, I piped straight into `cat` instead of copy-pasting the path:

```
find / -size 33c -user bandit7 -group bandit6 2>/dev/null | xargs cat
```

## Takeaway

`2>/dev/null` is basically mandatory once you're searching from `/` as a low-privileged user — otherwise the real result gets buried in permission errors. And `| xargs cat` saves a step when `find` only returns one hit.

**Password for next level:** `morbNTDkSW6jIlUc0ymOdMaLnOlFVAaj`
