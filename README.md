
Command Answers for the Bandit Labs : 

First open your terminal duh.
Resources I used - https://tldr.sh/

Level 0 : 
ssh bandit0@ bandit.labs.overthewire.org -p 2220
enter password
>> should see bandit0@... (implies that you logged in to the remote server)

Level 0->1 : 
cd ~
ls 
>> should see readme file
cat readme
obtain and note the password in linux terminal home dir in a new passwords.txt
exit the current remote server with ctrl + d or exit
rerun the ssh command with bandit 1 as username and use the newly found password
>> should do this at the end of every lvl with respective username

Level 1->2 :
cat ./- or cat -- -

Level 2->3 :
cat ./'--spaces in this filename--'

Level 3->4 : 
ls 
cd inhere
ls -a
cat ./'... Hiding-From-You'
 
Level 4->5 : 
cd inhere
file ./*

Level 5->6 : 
cd inhere
find . -size 1033c -type f ! -executable
 or
find . -size 1033c -type f ! -perm -111
cat ./maybehere07/.file2

Level 6->7 : 
find / -size 33c -user bandit7 -group bandit6 2>/dev/null
cat var/lib/dpkg/info/bandit7.password

Level 7->8 : 
ls 
>> should see data.txt
grep -C 1 "millionth" data.txt

Level 8->9 :
sort data.txt | uniq -u

Level 9->10 :
strings data.txt | grep "==*"
 or 
strings data.txt | grep "=\+" 
 or 
strings data.txt | grep -E "=+"

Level 10->11 :
cat data.txt | base64 -d
 or 
base64 -d data.txt
