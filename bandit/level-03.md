# Bandit Level 3

[<= Level 2](level-02.md) 

## Goal
Find the password to user bandit3 in the file named --spaces in this filename-- 

## Approach 
I first use ls to verify the file and try the cat ./ method to see if I can read 
the file since the file name contains hyphens. Another thing that can cause issues
is there being spaces in-between the file name, so I looked up if they require any
special handling and found you can wrap them in quotation marks. 

## Solution 
```bash
ls 
cat ./"--spaces in this filename--"
exit
ssh bandit3@bandit.labs.overthewire.org -p 2220
```
password: 7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME

## What I Learned 
Having spaces in a file name requires you to wrap the name in quotation marks so that
the command-line shell doesn't treat spaces as separators between different arguments. 

## Next 
[Level 4 =>](level-04.md) 



