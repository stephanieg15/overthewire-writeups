# Bandit Level 5
[<= Level 4](level-04.md) 

## Goal
Find the password to bandit5 in the only human-readable file in the
inhere directory. 

## Approach 
I used ls first to see the inhere folder and used cd inhere to get into
that folder. Once in I used ls again to see ten files named -file00 to 
-file09. I then used cat ./ and wrapped the file names in quotes and 
searched all the files starting from 0 until I reached the password on 
-file07. I later found out an easier way to search all the files without
using cat one at a time.

## Solution 
```bash
ls
cd inhere
ls
file ./*
cat ./"-file07"
exit
ssh bandit5@bandit.labs.overthewire.org -p 2220
```
password: 6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG

## What I learned
Instead of using cat and reading the files one by one, I found out you can
use file ./* (* = wildcard) to inspect every file at once. Using this showed
./-file07: ASCII text, which I then used cat ./"-file07" to get the password.
The rest of the files are raw binary(data) and ASCII text = human-readable. 

## Next 
[Level 6 =>](level-06.md) 
