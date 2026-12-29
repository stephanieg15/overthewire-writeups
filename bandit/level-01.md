# Bandit Level 1

[<= Level 0](level-00.md) 

## Goal
Login as user bandit1 and find the password in the readme file located in the home
directory using SSH.

## Approach
I first want to see the list of files on the directory, I know using ls will 
provide me with that. Next I want to read the readme file using cat, this gave
me the password 6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR. Now I have the password to 
login to bandit1. 

## Solution 

```bash
ls 
cat readme
exit
ssh bandit1@bandit.labs.overthewire.org -p 2220
``` 
password: 6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR

## What I learned 
I was confused trying to login to bandit1 still in bandit0, I didn't know I 
was suppose to exit that session first before trying the ssh for bandit1. 

## Next
[Level 2 =>](level-02.md) 
