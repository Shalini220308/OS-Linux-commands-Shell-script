# OS-Linux-commands-Shell-scripting
Operating systems Lab exercise
# Linux commands-Shell scripting
Linux commands-Shell scripting

# AIM:
To practice Linux Commands and Shell Scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Execute the following commands

### Step 3:

Testing the commands for the desired output. 

# COMMANDS:
### Create the following files file1, file2 as follows:
cat > file1
```
chanchal singhvi
c.k. shukla
s.n. dasgupta
sumit chakrobarty
^d
```
cat > file2
```
anil aggarwal
barun sengupta
c.k. shukla
lalit chowdury
s.n. dasgupta
^d
```
### Display the content of the files
cat < file1
## OUTPUT

<img width="566" height="113" alt="image" src="https://github.com/user-attachments/assets/d0e1538a-9296-4a4f-a444-d87bc25c5e98" />


cat < file2
## OUTPUT

<img width="577" height="140" alt="image" src="https://github.com/user-attachments/assets/61dd45b6-5877-44ba-95ab-8423bfd7596c" />


# Comparing Files
cmp file1 file2
## OUTPUT

<img width="622" height="47" alt="image" src="https://github.com/user-attachments/assets/0e7a1028-9051-4177-95aa-66c827e890d0" />

 
comm file1 file2
 ## OUTPUT

<img width="652" height="256" alt="image" src="https://github.com/user-attachments/assets/57fb67ad-4234-476e-b6f1-bb89becc2d0a" />

 
diff file1 file2
## OUTPUT

<img width="776" height="230" alt="image" src="https://github.com/user-attachments/assets/9e7d08ec-bcde-41f9-b864-32ac0d4faf54" />


#Filters

### Create the following files file11, file22 as follows:

cat > file11
```
Hello world
This is my world
^d
```
cat > file22
```
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
^d
```


cut -c1-3 file11
## OUTPUT

<img width="627" height="65" alt="image" src="https://github.com/user-attachments/assets/497daa56-508d-4538-ac86-2012a12ecd27" />


cut -d "|" -f 1 file22
## OUTPUT

<img width="662" height="90" alt="image" src="https://github.com/user-attachments/assets/85a44616-df08-4403-996a-9e162267f979" />


cut -d "|" -f 2 file22
## OUTPUT

<img width="686" height="91" alt="image" src="https://github.com/user-attachments/assets/00ada5c7-3edb-4ece-a6cd-aaaa42a4f396" />


cat < newfile 
```
Hello world
hello world
^d
````
cat > newfile 
Hello world
hello world
 
grep Hello newfile 
## OUTPUT

<img width="641" height="57" alt="image" src="https://github.com/user-attachments/assets/8591ea45-7971-4f5d-944d-d177e1864f73" />


grep hello newfile 
## OUTPUT

<img width="637" height="45" alt="image" src="https://github.com/user-attachments/assets/a2ae1b74-f615-4117-a5a5-f3dec5ca6248" />


grep -v hello newfile 
## OUTPUT

<img width="647" height="116" alt="image" src="https://github.com/user-attachments/assets/de4b7486-4f67-4805-9865-18a81e251b55" />


cat newfile | grep -i "hello"
## OUTPUT

<img width="797" height="67" alt="image" src="https://github.com/user-attachments/assets/0bf0c4fd-ce1a-4065-872b-e01640986f24" />


cat newfile | grep -i -c "hello"
## OUTPUT

<img width="855" height="50" alt="image" src="https://github.com/user-attachments/assets/4c700275-7eac-4e59-be5f-7e8a0f6bd051" />

grep -R ubuntu /etc
## OUTPUT

<img width="1305" height="663" alt="image" src="https://github.com/user-attachments/assets/a810d49a-ef57-4bef-805e-b54e6e934203" />


grep -w -n world newfile   
## OUTPUT

<img width="692" height="95" alt="image" src="https://github.com/user-attachments/assets/d6e598fa-19ff-402c-b38b-c743d8b9125e" />


cat < newfile 
```
Hello world
hello world
Linux is world number 1
Unix is predecessor
Linux is best in this World
^d
```

cat > newfile
```
Hello world
hello world
Linux is world number 1
Unix is predecessor
Linux is best in this World
^d
 ```
egrep -w 'Hello|hello' newfile 
## OUTPUT

<img width="762" height="70" alt="image" src="https://github.com/user-attachments/assets/d31170fb-dd88-4df3-ad0a-14f95e8a3f83" />


egrep -w '(H|h)ello' newfile 
## OUTPUT

<img width="786" height="66" alt="image" src="https://github.com/user-attachments/assets/d1d94e10-5c7f-4ac2-af6d-a28ef8fb0679" />


egrep -w '(H|h)ell[a-z]' newfile 
## OUTPUT

<img width="792" height="65" alt="image" src="https://github.com/user-attachments/assets/eb2ca45b-16ee-4f61-a5ab-9481b3696c43" />

egrep '(^hello)' newfile 
## OUTPUT

<img width="695" height="45" alt="image" src="https://github.com/user-attachments/assets/fe561633-4854-47e8-8ae1-0afcc3ff85f6" />


egrep '(world$)' newfile 
## OUTPUT

<img width="708" height="67" alt="image" src="https://github.com/user-attachments/assets/9e3e560b-b1aa-44e4-a3dd-03d015d0457b" />


egrep '(World$)' newfile 
## OUTPUT

<img width="688" height="50" alt="image" src="https://github.com/user-attachments/assets/6d76f47a-0596-4ab4-bddf-e6cba5f22d0c" />


egrep '((W|w)orld$)' newfile 
## OUTPUT

<img width="847" height="100" alt="image" src="https://github.com/user-attachments/assets/2b52635c-082f-4f3a-af0a-c2e1be68f6a6" />


egrep '[1-9]' newfile 
## OUTPUT

<img width="807" height="50" alt="image" src="https://github.com/user-attachments/assets/89042fdd-579b-41f0-9c6d-559e8f3535d9" />


egrep 'Linux.*world' newfile 
## OUTPUT

<img width="820" height="55" alt="image" src="https://github.com/user-attachments/assets/0ec80be5-0421-4ddc-b2cb-c5d55692a079" />


egrep 'Linux.*World' newfile 
## OUTPUT

<img width="812" height="50" alt="image" src="https://github.com/user-attachments/assets/c1f2ba24-e120-4d1c-9153-4f9b4edc24b9" />


egrep l{2} newfile
## OUTPUT

<img width="747" height="100" alt="image" src="https://github.com/user-attachments/assets/d4bdbe2f-6bdf-4bf3-ba51-86395605d97a" />


egrep 's{1,2}' newfile
## OUTPUT 

<img width="720" height="95" alt="image" src="https://github.com/user-attachments/assets/543dc86c-a9c2-4260-9acd-593d1b843f79" />


cat > file23
```
1001 | Ram | 10000 | HR
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
1003 | Joe |  7000 | Developer
1001 | Ram | 10000 | HR
^d
```


sed -n -e '3p' file23
## OUTPUT

<img width="707" height="50" alt="image" src="https://github.com/user-attachments/assets/19ac3748-1997-4966-bceb-d42382ee3d93" />


sed -n -e '$p' file23
## OUTPUT

<img width="773" height="46" alt="image" src="https://github.com/user-attachments/assets/d21c81fe-4d70-4937-ba64-1185b5946125" />


sed  -e 's/Ram/Sita/' file23
## OUTPUT

<img width="826" height="126" alt="image" src="https://github.com/user-attachments/assets/e64d56ae-1934-43b3-a41e-4dc3eb18117e" />


sed  -e '2s/Ram/Sita/' file23
## OUTPUT

<img width="805" height="122" alt="image" src="https://github.com/user-attachments/assets/14b690eb-ec7b-42a6-8372-245cd74b426d" />


sed  '/tom/s/5000/6000/' file23
## OUTPUT

<img width="848" height="126" alt="image" src="https://github.com/user-attachments/assets/7439f0f1-18dc-4357-9663-77c70d78497f" />

sed -n -e '1,5p' file23
## OUTPUT

<img width="770" height="121" alt="image" src="https://github.com/user-attachments/assets/96c787eb-2954-4365-89c0-40261adccb16" />


sed -n -e '2,/Joe/p' file23
## OUTPUT

<img width="830" height="76" alt="image" src="https://github.com/user-attachments/assets/a4279500-654e-442a-abd7-c70c11c60a29" />


sed -n -e '/tom/,/Joe/p' file23
## OUTPUT

<img width="846" height="75" alt="image" src="https://github.com/user-attachments/assets/c1b882fb-92b5-40ac-8dde-2bb962504521" />


seq 10 
## OUTPUT

<img width="500" height="271" alt="image" src="https://github.com/user-attachments/assets/8e35c394-012a-4763-b84f-3d6b52560aea" />


seq 10 | sed -n '4,6p'
## OUTPUT

<img width="722" height="100" alt="image" src="https://github.com/user-attachments/assets/5c566165-c803-4f5e-9eac-1d0ecba5568d" />


seq 10 | sed -n '2,~4p'
## OUTPUT

<img width="746" height="98" alt="image" src="https://github.com/user-attachments/assets/6b075b37-4f32-4cca-91a0-55f92d3a9a85" />


seq 3 | sed '2a hello'
## OUTPUT

<img width="752" height="125" alt="image" src="https://github.com/user-attachments/assets/cd654225-7c09-4da8-9d4d-c82b01ba8a98" />


seq 2 | sed '2i hello'
## OUTPUT

<img width="752" height="100" alt="image" src="https://github.com/user-attachments/assets/85d7ee33-1cba-41a8-84a5-3a6e23d30a74" />


seq 10 | sed '2,9c hello'
## OUTPUT

<img width="797" height="100" alt="image" src="https://github.com/user-attachments/assets/14ba119e-ba06-4b46-96ee-25d5aa62cb80" />

sed -n '2,4{s/^/$/;p}' file23
## OUTPUT

<img width="863" height="97" alt="image" src="https://github.com/user-attachments/assets/2f2a4fd0-1a87-455e-ad2c-d50b1964f392" />


sed -n '2,4{s/$/*/;p}' file23

<img width="812" height="93" alt="image" src="https://github.com/user-attachments/assets/3df3e61f-86bd-45d5-951f-325a19eafe68" />


#Sorting File content
cat > file21
```
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
``` 
sort file21
## OUTPUT

<img width="657" height="145" alt="image" src="https://github.com/user-attachments/assets/8f30cf47-d804-443d-8c32-cef41b69ca14" />


cat > file22
```
1001 | Ram | 10000 | HR
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
``` 
uniq file22
## OUTPUT

<img width="583" height="148" alt="image" src="https://github.com/user-attachments/assets/6f07193e-bd92-4524-9e95-1aa964ab8090" />


#Using tr command

cat file23 | tr [:lower:] [:upper:]
 ## OUTPUT

<img width="921" height="121" alt="image" src="https://github.com/user-attachments/assets/b6103927-92f8-40d8-b961-299808bf620b" />


cat < urllist.txt
```
www. yahoo. com
www. google. com
www. mrcet.... com
^d
 ```
cat > urllist.txt
```
www. yahoo. com
www. google. com
www. mrcet.... com
 ```
cat urllist.txt | tr -d ' '
 ## OUTPUT

<img width="822" height="97" alt="image" src="https://github.com/user-attachments/assets/b6ac6336-1975-451a-91c8-9ab53f9046df" />

 
cat urllist.txt | tr -d ' ' | tr -s '.'
## OUTPUT

<img width="937" height="100" alt="image" src="https://github.com/user-attachments/assets/71731e91-7f78-45ea-80b1-a20c02a61497" />


#Backup commands
tar -cvf backup.tar *
## OUTPUT

<img width="907" height="67" alt="image" src="https://github.com/user-attachments/assets/de88e6ab-d56f-43a7-90e2-903ae96fe869" />


mkdir backupdir
 
mv backup.tar backupdir

cd backupdir
 
tar -tvf backup.tar
## OUTPUT

<img width="838" height="77" alt="image" src="https://github.com/user-attachments/assets/21f9fa84-a684-4547-92ba-12b4bff963e8" />


tar -xvf backup.tar
## OUTPUT

<img width="815" height="78" alt="image" src="https://github.com/user-attachments/assets/496cbac5-5fbf-42e8-877f-9c8190e3a8e9" />


gzip backup.tar

ls .gz
## OUTPUT


 
gunzip backup.tar.gz
## OUTPUT

 
# Shell Script
```
echo '#!/bin/sh' > my-script.sh
echo 'echo Hello World‘; exit 0 >> my-script.sh
```
chmod 755 my-script.sh
./my-script.sh
## OUTPUT

 
cat << stop > herecheck.txt
```
hello in this world
i cant stop
for this non stop movement
stop
```

cat herecheck.txt
## OUTPUT

<img width="577" height="85" alt="image" src="https://github.com/user-attachments/assets/0d540646-d351-4dab-b222-d6950d08bca4" />


cat < scriptest.sh 
```bash
\#!/bin/sh
echo “File name is $0 ”
echo "File name is " `basename $0`
echo “First arg. is ” $1
echo “Second arg. is ” $2
echo “Third arg. is ” $3
echo “Fourth arg. is ” $4
echo 'The $@ is ' $@
echo 'The $\# is ' $1#
echo 'The $$ is ' $$
ps
^d
 ```

cat scriptest.sh 
```bash
\#!/bin/sh
echo “File name is $0 ”
echo "File name is " `basename $0`
echo “First arg. is ” $1
echo “Second arg. is ” $2
echo “Third arg. is ” $3
echo “Fourth arg. is ” $4
echo 'The $@ is ' $@
echo 'The $\# is ' $\#
echo 'The $$ is ' $$
ps
```
 
chmod 777 scriptest.sh
 
./scriptest.sh 1 2 3

## OUTPUT

<img width="741" height="231" alt="image" src="https://github.com/user-attachments/assets/e9ef86ad-d82b-4b36-accc-4b432846b367" />

 
ls file1
## OUTPUT

<img width="526" height="78" alt="image" src="https://github.com/user-attachments/assets/d347763e-29e5-4ef7-8fa0-b9669e424ec3" />


echo $?
## OUTPUT 

<img width="472" height="43" alt="image" src="https://github.com/user-attachments/assets/ea66e148-d81e-4733-8162-f1cd1af9024c" />


./one
bash: ./one: Permission denied
 
echo $?
## OUTPUT 
 
abcd
 
echo $?
 ## OUTPUT

<img width="550" height="82" alt="image" src="https://github.com/user-attachments/assets/a4c1c149-a7f3-4003-9366-2c02693c52f6" />

 
# mis-using string comparisons

cat < strcomp.sh 
```bash
\#!/bin/bash
val1=baseball
val2=hockey
if [ $val1 \> $val2 ]
then
echo "$val1 is greater than $val2"
else
echo "$val1 is less than $val2"
fi
^d
```

cat strcomp.sh 
```bash
\#!/bin/bash
val1=baseball
val2=hockey
if [ $val1 \> $val2 ]
then
echo "$val1 is greater than $val2"
else
echo "$val1 is less than $val2"
fi
```
##OUTPUT

<img width="582" height="233" alt="image" src="https://github.com/user-attachments/assets/ecfe0869-2dca-4407-ac6c-aa9d055a16de" />


chmod 755 strcomp.sh
 
./strcomp.sh 
## OUTPUT

<img width="706" height="292" alt="image" src="https://github.com/user-attachments/assets/7acd8675-3643-4b28-9562-1d0b807b2191" />


# check file ownership
cat < psswdperm.sh 
```bash
\#!/bin/bash
if [ -O /etc/passwd ]
then
echo “You are the owner of the /etc/passwd file”
else
echo “Sorry, you are not the owner of the /etc/passwd file”
fi
^d
```

cat psswdperm.sh 
```bash
/#!/bin/bash
if [ -O /etc/passwd ]
then
echo “You are the owner of the /etc/passwd file”
else
echo “Sorry, you are not the owner of the /etc/passwd file”
fi
 ```
./psswdperm.sh
## OUTPUT

<img width="727" height="230" alt="image" src="https://github.com/user-attachments/assets/210a906d-3ea7-4277-9086-e322e7af11a3" />


# check if with file location
cat>ifnested.sh 
```bash
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
^d
```
cat ifnested.sh 
```
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
```

./ifnested.sh 
## OUTPUT

<img width="636" height="482" alt="image" src="https://github.com/user-attachments/assets/edef0785-30b1-4551-8942-4ca1f8f0592a" />


# using numeric test comparisons
cat > iftest.sh 
```bash
\#!/bin/bash
val1=10
val2=11
if [ $val1 -gt 5 ]
then
echo “The test value $val1 is greater than 5”
fi
if [ $val1 -eq $val2 ]
then
echo “The values are equal”
else
echo “The values are different”
fi
^d
```


cat iftest.sh 
```bash
\#!/bin/bash
val1=10
val2=11
if [ $val1 -gt 5 ]
then
echo “The test value $val1 is greater than 5”
fi
if [ $val1 -eq $val2 ]
then
echo “The values are equal”
else
echo “The values are different”
fi
```

$ chmod 755 iftest.sh
 
$ ./iftest.sh 
##OUTPUT

<img width="787" height="415" alt="image" src="https://github.com/user-attachments/assets/10046aff-a97b-414b-b11c-311771f8440e" />


# check if a file
cat > ifnested.sh 
```bash
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
^d
```

cat ifnested.sh 
```bash
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
```

$ chmod 755 ifnested.sh
 
$ ./ifnested.sh 
##OUTPUT



# looking for a possible value using elif
cat elifcheck.sh 
```bash
\#!/bin/bash
if [ $USER = Ram ]
then
echo "Welcome $USER"
echo "Please enjoy your visit"
elif [ $USER = Rahim ]
then
echo "Welcome $USER"
echo "Please enjoy your visit"
elif [ $USER = Robert ]
then
echo "Special testing account"
elif [ $USER = gganesh ]
then
echo "$USER, Do not forget to logout when you're done"
else
echo "Sorry, you are not allowed here"
fi
```

$ chmod 755 elifcheck.sh
 
$ ./elifcheck.sh 
## OUTPUT

<img width="742" height="463" alt="image" src="https://github.com/user-attachments/assets/20e87666-ef56-484c-aa99-809b37c6942d" />


# testing compound comparisons
cat> ifcompound.sh 
```bash
\#!/bin/bash
if [ -d $HOME ] && [ -w $HOME ]
then
echo "The file exists and you can write to it"
else
echo "I cannot write to the file"
fi
```
$ chmod 755 ifcompound.sh
$ ./ifcompound.sh 
## OUTPUT

<img width="765" height="235" alt="image" src="https://github.com/user-attachments/assets/0b862a0c-0c46-4680-9b0a-a40b94cffb5e" />


# using the case command
cat >casecheck.sh 
```bash
case $USER in
Ram | Robert)
echo "Welcome, $USER"
echo "Please enjoy your visit";;
Rahim)
echo "Special testing account";;
gganesh)
echo "$USER, Do not forget to log off when you're done";;
*)
echo "Sorry, you are not allowed here";;
esac
```
$ chmod 755 casecheck.sh 
 
$ ./casecheck.sh 

<img width="907" height="417" alt="image" src="https://github.com/user-attachments/assets/b10d6cc5-dd1e-456d-96a2-2fe0dc4bd65d" />

 
cat > whiletest
```bash
#!/bin/bash
#while command test
var1=10
while [ $var1 -gt 0 ]
do
echo $var1
var1=$[ $var1 - 1 ]
done
```
$ chmod 755 whiletest.sh
 
$ ./whiletest.sh

 <img width="672" height="417" alt="image" src="https://github.com/user-attachments/assets/6df64700-d0d4-4c82-a434-a72368d8476f" />

 
cat untiltest.sh 
```bash
\#using the until command
var1=100
until [ $var1 -eq 0 ]
do
echo $var1
var1=$[ $var1 - 25 ]
done
``` 
$ chmod 755 untiltest.sh
 
 <img width="726" height="293" alt="image" src="https://github.com/user-attachments/assets/0bc7e740-5048-48e7-b2c2-4347fbb3fb8f" />

 
cat forin1.sh 
```bash
\#!/bin/bash
\#basic for command
for test in Alabama Alaska Arizona Arkansas California Colorado
do
echo The next state is $test
done
 ```
 
$ chmod 755 forin1.sh

 
cat forin2.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don't know if this'll work
do
echo “word:$test”
done
 ```
 
$ chmod 755 forin2.sh


 
cat forin2.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don't know if this'll work
do
echo “word:$test”
done
```
$ chmod 755 forin2.sh
 
$ ./forin2.sh 

<img width="706" height="232" alt="image" src="https://github.com/user-attachments/assets/82b02e65-6757-4777-bbb6-0ec4a3cbeba3" />

 
cat forin3.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don\'t know if "this'll" work
do
echo "word:$test"
done
```
$ ./forin3.sh 

<img width="736" height="288" alt="image" src="https://github.com/user-attachments/assets/680b72d9-517f-46e4-972e-20d7978c2409" />

 
cat forin1.sh 
```bash
#!/bin/bash
# basic for command
for test in Alabama Alaska Arizona Arkansas California Colorado
do
echo The next state is $test
done
```
$ chmod 755 forin1.sh

## OUTPUT

<img width="751" height="293" alt="image" src="https://github.com/user-attachments/assets/8ddfcabc-0abf-4a33-a0c0-2fc3486a7052" />

cat forinfile.sh 
```bash
#!/bin/bash
# reading values from a file
file="cities"
for state in `cat $file`
do
echo "Visit beautiful $file“
done
```
$ chmod 777 forinfile.sh

<img width="652" height="333" alt="image" src="https://github.com/user-attachments/assets/2cae0223-b189-43e8-905f-94c608cd906f" />


$ cat cities
Hyderabad
Alampur
Basara
Warangal
Adilabad
Bhadrachalam
Khammam

## OUTPUT

<img width="661" height="187" alt="image" src="https://github.com/user-attachments/assets/5b630468-0e16-4170-ba4b-3dfea85ecebc" />


cat forctype.sh 
```bash
#!/bin/bash
# testing the C-style for loop
for (( i=1; i <= 5; i++ ))
do
echo "The value of i is $i"
done
````
$ chmod 755 forctype.sh
$ ./forctype.sh 
## OUTPUT

<img width="666" height="272" alt="image" src="https://github.com/user-attachments/assets/be3f18be-e10f-4b61-840e-794024c40e3a" />


cat forctype1.sh 
```bash
#!/bin/bash
# multiple variables
for (( a=1, b=5; a <= 5; a++, b-- ))
do
echo "$a - $b"
done
```
$ chmod 755 forctype.sh
$ ./forctype1.sh 
## OUTPUT

<img width="686" height="271" alt="image" src="https://github.com/user-attachments/assets/8b69959f-c8d8-4d83-85f3-7fd7403fd088" />


cat fornested1.sh 
```bash
#!/bin/bash
# nesting for loops
for (( a = 1; a <= 3; a++ ))
do
echo "Starting loop $a:"
for (( b = 1; b <= 3; b++ ))
do
echo " Inside loop: $b"
done
done
```
$ chmod 755 fornested1.sh
 
$ ./fornested1.sh 
 ## OUTPUT

<img width="812" height="502" alt="image" src="https://github.com/user-attachments/assets/11249b76-0ebf-43b5-964c-91a5932c9e44" />

 
cat forbreak.sh 
```bash
#!/bin/bash
# breaking out of a for loop
for var1 in 1 2 3 4 5
do
if [ $var1 -eq 3 ]
then
break
fi
echo "Iteration number: $var1"
done
echo "The for loop is completed“
```
## OUTPUT

$ chmod 755 forbreak.sh
 
$ ./forbreak.sh 

<img width="780" height="337" alt="image" src="https://github.com/user-attachments/assets/a7cc1988-f8d3-43c4-b893-2bb1a3fb343f" />

 
cat forbreak.sh 
```bash
#!/bin/bash
# breaking out of a for loop
for var1 in 1 2 3 4 5
do
if [ $var1 -eq 3 ]
then
continue
fi
echo "Iteration number: $var1"
done
echo "The for loop is completed“
```

 
$ chmod 755 forcontinue.sh
 
$ ./forcontinue.sh 
## OUTPUT

<img width="753" height="381" alt="image" src="https://github.com/user-attachments/assets/545c735f-8c4f-4476-9c95-058a7f3bb93e" />

 
cat exread.sh 
```bash
#!/bin/bash
# testing the read command
echo -n "Enter your name: "
read name
echo "Hello $name, welcome to my program. "
 ```
 
$ chmod 755 exread.sh 
 
$ ./exread.sh 
## OUTPUT

<img width="697" height="187" alt="image" src="https://github.com/user-attachments/assets/a7d1a482-73e7-4e1b-8586-ea3d7c7ab631" />


 cat exread1.sh
```bash
#!/bin/bash
# testing the read command
read -p "Enter your name: " name
echo "Hello $name, welcome to my program. “
``` 
$ chmod 755 exread1.sh 

## OUTPUT

<img width="693" height="162" alt="image" src="https://github.com/user-attachments/assets/94029b37-4551-47c4-9908-be7833a19760" />


$ ./exread1.sh 
 
cat funcex.sh
```bash
#!/bin/bash
# trying to access script parameters inside a function
function func {
echo $[ $1 * $2 ]
}
if [ $# -eq 2 ]
then
value=`func $1 $2`
echo "The result is $value"
else
echo "Usage: badtest1 a b"
fi
```
## OUTPUT
 ./funcex.sh 

<img width="887" height="287" alt="image" src="https://github.com/user-attachments/assets/91678f5d-89de-4dc4-a0a0-2afe7a4f3adb" />

 
 ./funcex.sh 1 2

<img width="703" height="40" alt="image" src="https://github.com/user-attachments/assets/3736f880-b112-4ff2-a6d7-784e0025250e" />

 
cat argshift.sh
```bash
#!/bin/bash 
 while (( "$#" )); do 
  echo $1 
  shift 
done
```
$ chmod 777 argshift.sh

## OUTPUT
$ ./argshift.sh 1 2 3

<img width="686" height="80" alt="image" src="https://github.com/user-attachments/assets/e2284a0a-ef75-47f1-b84d-84be382b2bda" />

 
 cat argshift1.sh
```bash
 #/bin/bash 
 # store arguments in a special array 
args=("$@") 
# get number of elements 
ELEMENTS=${#args[@]} 
 # echo each element in array  
# for loop 
for (( i=0;i<$ELEMENTS;i++)); do 
    echo ${args[${i}]} 
done
```
$ chmod 777 argshift.sh
## OUTPUT
$ ./argshift.sh 1 2 3

<img width="737" height="80" alt="image" src="https://github.com/user-attachments/assets/9c321707-a694-42b2-a36d-211642bf2720" />

 
cat argshift.sh
```bash
#!/bin/bash 
set -x 
while (( "$#" )); do 
  echo $1 
  shift 
done
set +x
```
## OUTPUT
 ./argshift.sh 1 2 3

 <img width="737" height="80" alt="image" src="https://github.com/user-attachments/assets/24f4831f-9a9a-434d-a655-d41ccc489844" />

 
cat > nc.awk
```bash
BEGIN{}
{
print len=length($0),"\t",$0 
wordcount+=NF
chrcnt+=len
}
END {
print "total characters",chrcnt 
print "Number of Lines are",NR
print "No of Words count:",wordcount
}
 ```
cat>data.dat
```bash
bcdfghj
abcdfghj
bcdfghj
ebcdfghj
bcdfghj
ibcdfghj
bcdfghj
obcdfghj
bcdfghj
ubcdfghj
```
awk -f nc.awk data.dat
## OUTPUT 

<img width="697" height="295" alt="image" src="https://github.com/user-attachments/assets/da5e1494-c19d-49f0-86d7-0e01ddb41ce7" />

 
cat > palindrome.sh
```bash
#num=545
echo "Enter the number"
read num
s=0
rev=""
temp=$num
while [ $num -gt 0 ]
do
	# Get Remainder
	s=$(( $num % 10 ))
	# Get next digit
	num=$(( $num / 10 ))
	# Store previous number and
	# current digit in reverse
	rev=$( echo ${rev}${s} )
done
if [ $temp -eq $rev ];
then
	echo "Number is palindrome"
else
	echo "Number is NOT palindrome"
fi
```
## OUTPUT 

<img width="622" height="85" alt="image" src="https://github.com/user-attachments/assets/944d88cd-a725-46ff-a9b0-3b1a68bbb85e" />


# RESULT:
The Commands are executed successfully.
