```
                    ___           ___          _____                            
     _____         /  /\         /__/\        /  /::\       ___           ___   
    /  /::\       /  /::\        \  \:\      /  /:/\:\     /  /\         /  /\  
   /  /:/\:\     /  /:/\:\        \  \:\    /  /:/  \:\   /  /:/        /  /:/  
  /  /:/~/::\   /  /:/~/::\   _____\__\:\  /__/:/ \__\:| /__/::\       /  /:/   
 /__/:/ /:/\:| /__/:/ /:/\:\ /__/::::::::\ \  \:\ /  /:/ \__\/\:\__   /  /::\   
 \  \:\/:/~/:/ \  \:\/:/__\/ \  \:\~~\~~\/  \  \:\  /:/     \  \:\/\ /__/:/\:\  
  \  \::/ /:/   \  \::/       \  \:\  ~~~    \  \:\/:/       \__\::/ \__\/  \:\ 
   \  \:\/:/     \  \:\        \  \:\         \  \::/        /__/:/       \  \:\
    \  \::/       \  \:\        \  \:\         \__\/         \__\/         \__\/
     \__\/         \__\/         \__\/                                          
```

# Bandit — Levels 0–13

Personal training notes from working through [OverTheWire's Bandit wargame](https://overthewire.org/wargames/bandit/). The kind of first reps a junior red teamer puts in before touching anything real: reading systems carefully instead of guessing, and writing down what actually happened instead of what "should" happen.

Each level's password gets recorded once solved — not because it's sensitive (Bandit is a shared public training box, and the whole point is that you earn it yourself), but as proof-of-work for this portfolio. What matters is still the method, not the string itself.

## Skills demonstrated

- Comfortable operating over SSH on a remote Linux box
- Filesystem enumeration (`ls`, `find`, permissions, ownership)
- Handling adversarial/awkward filenames (dashes, spaces, dotfiles) without guessing
- Text processing and filtering (`grep`, `sort`/`uniq`, `strings`)
- Basic encoding/cipher handling (base64, ROT13)
- Identifying file types by signature and unwrapping layered compression
- Documenting findings clearly and concisely — a habit that matters more in red teaming than people expect

## Levels

| Level | Challenge | Core skill |
|-------|-----------|------------|
| [0 → 1](levels/level0.md) | Log in and find a password in a file | SSH basics, `cat` |
| [1 → 2](levels/level1.md) | Read a file named `-` | Handling awkward filenames |
| [2 → 3](levels/level2.md) | Read a file with spaces in its name | Quoting / escaping |
| [3 → 4](levels/level3.md) | Find a hidden file inside a directory | `ls -a`, hidden files |
| [4 → 5](levels/level4.md) | Find the one human-readable file among decoys | `file` |
| [5 → 6](levels/level5.md) | Find a file by exact size + non-executable | `find -size ! -executable` |
| [6 → 7](levels/level6.md) | Find a file by size, owner and group, from root | `find`, `-user`/`-group`, `xargs` |
| [7 → 8](levels/level7.md) | Find a password next to a marker word in a big file | `grep` |
| [8 → 9](levels/level8.md) | Find the one non-duplicate line in a file | `sort` \| `uniq -u` |
| [9 → 10](levels/level9.md) | Find readable text buried in binary data | `strings` \| `grep` |
| [10 → 11](levels/level10.md) | Decode a base64 file | `base64 -d` |
| [11 → 12](levels/level11.md) | Decode a ROT13 file | `tr` / `sed` |
| [12 → 13](levels/level12.md) | Unwrap a hexdump wrapped in layered compression | `xxd`, file signatures, `bzip2`/`gzip`/`tar` |

## Notes

See [NOTES.md](NOTES.md) for my running annotations — what I did, what tripped me up, what it means for how I'd approach recon later on.

## Setup, if you want to follow along

```
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

Password for level 0 is `bandit0` (publicly given by OverTheWire to get started). Everything after that you earn.
