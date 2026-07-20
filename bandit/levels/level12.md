```
                  ___           ___                                      ___     
      ___        /__/\         /  /\                        ___         /  /\    
     /  /\      _\_ \:\       /  /:/_                      /__/\       /  /:/_   
    /  /:/     /__/\ \:\     /  /:/ /\    ___     ___      \  \:\     /  /:/ /\  
   /  /:/     _\_ \:\ \:\   /  /:/ /:/_  /__/\   /  /\      \  \:\   /  /:/ /:/_ 
  /  /::\    /__/\ \:\ \:\ /__/:/ /:/ /\ \  \:\ /  /:/  ___  \__\:\ /__/:/ /:/ /\
 /__/:/\:\   \  \:\ \:\/:/ \  \:\/:/ /:/  \  \:\  /:/  /__/\ |  |:| \  \:\/:/ /:/
 \__\/  \:\   \  \:\ \::/   \  \::/ /:/    \  \:\/:/   \  \:\|  |:|  \  \::/ /:/ 
      \  \:\   \  \:\/:/     \  \:\/:/      \  \::/     \  \:\__|:|   \  \:\/:/  
       \__\/    \  \::/       \  \::/        \__\/       \__\::::/     \  \::/   
                 \__\/         \__\/                         ~~~~       \__\/    
```

# Level 12 → 13

**Goal:** `data.txt` is a hexdump of a file that's been compressed several times, stacked (e.g. gzip inside bzip2 inside tar). Have to peel it back one layer at a time.

## What I did

Worked in a scratch directory instead of touching the original file:

```
mktemp -d
cp data.txt /tmp/<the-generated-dir>/data
cd /tmp/<the-generated-dir>
```

Converted the hexdump back into real binary:

```
xxd -r data converted_data
```

Then, before assuming anything about the file, checked its actual signature (the first few bytes any file type starts with):

```
xxd converted_data | head
```

Compared that against [a list of file signatures](https://en.wikipedia.org/wiki/List_of_file_signatures) — e.g. `425a68` = bzip2, `1f8b` = gzip, `7573746172` further in = tar. Renamed the file with the matching extension and decompressed:

```
mv converted_data converted_data.bz2 && bzip2 -d converted_data.bz2
# or
mv converted_data converted_data.gz && gzip -d converted_data.gz
# or
mv converted_data converted_data.tar && tar -xf converted_data.tar
```

Then repeated the whole check-signature → rename → decompress loop on the *new* output file, since it was compressed multiple times in a row, until what was left was plain text with the password in it.

## Takeaway

The core trick is: never assume the file type, check the actual byte signature every single time, and expect to loop the same three steps more than once. Doing it in a temp dir also meant I could blow away a botched attempt without worrying about the original `data.txt`.

**Password for next level:** `FO5dwFsc0cbaIiH0h8J2eUks2vdTDwAn`
