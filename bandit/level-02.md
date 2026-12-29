# Bandit Level 2

[<= Level 1](level-01.md)

## Goal 
Find the password in the file named - and login as user bandit2.

## Approach 
I want to use ls first to verify the file and then use the cat 
command to read inside the file for the password.

## Solution 
```bash
ls
cat ./-
exit
ssh bandit2@bandit.labs.overthewire.org -p 2220
```
password: PK8fYLZg2hnHSz83plBL1iEPKdD3QToB

## What I learned 
Since the file name is a hyphen, it caused the command line to 
mistake it as an actual command rather than a file name. So I 
was experiencing this problem when trying to use cat -, instead
I added ./ in front of - to be able to read the file and get the
password. 

Tip: when trying to exit the command line mistake from cat-, 
use control + d. 

## Next 
[Level 3 =>](level-03.md) 

