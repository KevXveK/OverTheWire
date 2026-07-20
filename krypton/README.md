```
      ___           ___                       ___                     ___           ___     
     /__/|         /  /\          ___        /  /\        ___        /  /\         /__/\    
    |  |:|        /  /::\        /__/|      /  /::\      /  /\      /  /::\        \  \:\   
    |  |:|       /  /:/\:\      |  |:|     /  /:/\:\    /  /:/     /  /:/\:\        \  \:\  
  __|  |:|      /  /:/~/:/      |  |:|    /  /:/~/:/   /  /:/     /  /:/  \:\   _____\__\:\ 
 /__/\_|:|____ /__/:/ /:/___  __|__|:|   /__/:/ /:/   /  /::\    /__/:/ \__\:\ /__/::::::::\
 \  \:\/:::::/ \  \:\/:::::/ /__/::::\   \  \:\/:/   /__/:/\:\   \  \:\ /  /:/ \  \:\~~\~~\/
  \  \::/~~~~   \  \::/~~~~     ~\~~\:\   \  \::/    \__\/  \:\   \  \:\  /:/   \  \:\  ~~~ 
   \  \:\        \  \:\           \  \:\   \  \:\         \  \:\   \  \:\/:/     \  \:\     
    \  \:\        \  \:\           \__\/    \  \:\         \__\/    \  \::/       \  \:\    
     \__\/         \__\/                     \__\/                   \__\/         \__\/    
```

# Krypton — Levels 0–2 (3 in progress)

Personal notes from [OverTheWire's Krypton wargame](https://overthewire.org/wargames/krypton/) — classic cipher-breaking rather than Linux fundamentals: base64, ROT13, Caesar shifts, and eventually frequency analysis and more involved crypto.

## Skills demonstrated

- Recognizing common encodings/ciphers on sight (base64 padding, ROT13-looking text)
- Reusing the same command-line techniques across different environments (base64/ROT13 overlap directly with Bandit)
- Setting up a working environment for a provided tool (temp dir, symlinks, permissions) instead of just running a one-liner
- Starting to reason about ciphers analytically (frequency analysis) once simple shifts stop being enough

## Levels

| Level | Challenge | Core skill |
|-------|-----------|------------|
| [0 → 1](levels/level0.md) | Decode a base64 password | `base64 -d` |
| [1 → 2](levels/level1.md) | Decode a ROT13 password | `tr` |
| [2 → 3](levels/level2.md) | Decode Caesar cipher (shift 3) output from a provided tool | `mktemp`, symlinks, manual shift |
| [3 → 4](levels/level3.md) | Break a substitution cipher | Frequency analysis (in progress) |

## Notes

See [NOTES.md](NOTES.md) for my running annotations.
