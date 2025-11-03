# Lab 4 – Linux Commands

### Exercise 1
**Command:**
```bash
cd ~
ls -l

## Exercise 2
ls -a ~

## Exercise 3
ls -lh /etc

## Exercise 4
ls -lt /etc

## Exercise 5
ls -R ~

## Exercise 6
ls /bin | more

## Exercise 7
ls /usr/bin | grep zip

## Exercise 8
```bash
find /home -type f -empty 2>/dev/null

## Exercise 9
```bash
find ~ -type f > ~/my_files.txt

## Exercise 10
find / -user "$USER" 2>/dev/null

## Exercise 11
find ~ -type f -mtime -1

## Exercise 12
find /usr -type f -iname "*mozilla*" 2>/dev/null

## Exercise 13
find /usr -type d -name bin
