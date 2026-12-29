# Bandit Level 4
[<= Level 3](level-03.md) 

## Goal
Find the password to user bandit4 in a hidden file in the inhere directory.

## Approach 
I first used ls to see the inhere folder, then I used the cd inhere command to 
get into that folder. I then used the find command to find the hidden folder named
...Hiding-From-You. I typed cat ./"...Hiding-From-You" to get the password. 

## Solution 
```bash 
ls 
cd inhere
find
cat ./"...Hiding-From-You"
exit
ssh bandit4@bandit.labs.overthewire.org -p 2220
```
password: xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq

## What I learned
Using the find command helps to locate any hidden files that you can't see by 
just using the ls command. 

## Next
[Level 5 =>](level-05.md) 
