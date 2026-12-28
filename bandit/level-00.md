# Bandit Level 0 

## Goal
Connect to the Bandit server via SSH as the user 'bandit0'. 

## Approach 
I've used SSH maybe twice before, so I had to look up the syntax. The 
level page told me the host is 'bandit.labs.overthewire.org', the user
is 'bandit0', and the password is 'bandit0'. The one thing I almost 
missed is the port being 2220 and not the usual 22. 

## Solution 

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```
### password: bandit0
The first time I connected it asked me to confirm the host fingerprint.
I typed yes and it let me in.

## What I learned 
SSH syntax is ssh user@host -p port. The -p flag is how you point at a
non-default port, I assumed it was always 22. 

The host fingerprint prompt on the first connect is normal. SSH is just
checking I'm connected to the server I think I am. Not a warning but
just a confirmation. 

## Next
[Level 1 =>](level-01.md) 
