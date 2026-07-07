

#Linux Cheatsheet - updated on master
Linux Cheatsheet



#Bash commands – cheatsheet

File 

pushd -  see previous dir

cp /home/dapo/Desktop/target_file /home/dapo/Documents/  # to copy files to another path

cp file1 file2 # to rename file1 to file2

mv /home/dapo/Desktop/target_file /home/dapo/Documents/  # to move files to another path

tree -  to see a three view of  filesystem

tree -d to see tree view and their relatives


Hardlink

touch file1 – create file

ln file1 file2  -  hardlink
ls -li file 

wc – word count

ls -la  # to list files and permissions

cat file -  print file content

less – to show less 

head – show first line of a file

tail – show last line   

mkdir – to make directory

rmdir – to remove directory

rm – remove a file

rm  -f  forcefully remove  a file

rm -i  interactively remove a file

mv – rename a file 
ps$1  - to show process id tty and time the app has been running

ls -LR – to show directories and their content

>  - to send something to a file
 
do_something 2> error-file -  to send to an error file


 find -name name of file – to find a file

find -name *.extention – to find a file whem you only recall the extensions

find -iname FiLe – to find a file ignoring case
  
find -type *.extention – to find a file by extension type

ls var/log -sh – to check the yte usage of a listing

find -name “*.swp” -exec rm {} ‘;’  - to find and remove all .swp extensions


grep -find / ctime 3 -to find file based on when last created/last-read or modified

grep -r “search term” # to find a search term recursively

find / -size 0 – to find file based on bytes

find . -type f -exec grep -H log {} \ - to find and list all file
dpkg –-list | less  - to see the packages on the system 

dpkg –-listfiles  bzip2 -  to see the content of a package   


kill -SIGKILL <pid> - to kill a process
kill -9 <pid> - to kill a process

killall process name


ps – to see processes

ps -lf – To see processes withproiorities 

w -  to check load average of proceeses

top – to check processes

su – switch name

chmod  600  /path/file/    # to set permission to a file

diff file file1 

uname # show os type

pwd   #print working directory

whoami #to show username

hostname -I – to show ip adddress


	
#processes
ps aux | grep name -find process killall processname - kill by name

#networking
ping-c 4 google.com - test connection
curl -I https://site.com - check headers
ssh user@ip - connect to remote server
