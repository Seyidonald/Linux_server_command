# Linux_command_project

# Linux_server_command
### Linux is a program or utility that runs in the CLI. 
### CLI is a text-based environment where interaction with the terminal takes place. 
### Functions of Linux-CLI 
•⁠  ⁠install packages
•⁠  ⁠manipulate files & directories
•⁠  ⁠configure systems.
1. 
### Syntax for linux commandName [option(s)][parameter(s)] E.g
•⁠  ⁠![A commandName ls. this is used to list files in a folder](./img/1.%20CommandName.jpg)

2. 
### CommandName with option and flag is used to give an extra information for the listed file
•⁠  ⁠![CommanName [option or flag] ls -l. used to give extra information for each listed file](./img/2.%20commandName%20[options].jpg)

3. 
### the commandName & parameter provides information or data to execute desired action
•⁠  ⁠![commandName [parameter]. mkdir photos. provides information or data required to execute desired action](./img/3.%20mkdir%20photos.jpg)

 
### Manipulating files and directories in linux. ⁠ sudo ⁠ command.. superuserdo. allows a terminal to be run with security(permission) privileges of another user. 
4. 
 ### an established connected terminal
 - ![a ssh connected terminal](./img/4.%20a%20connected%20ssh.jpg)

5. 
### Creating a failed folder in a restricted location
 - ![A failed folder creation in a restricted location. mkdir /root/example: permission denied](./img/5.%20a%20failed%20mkdir.jpg)

6.
 ### Creating a folder successfully using the sudo cmd
 - ![a successfully executed command using sudo mkdir /root/example](./img/6.%20using%20sudo%20to%20create%20a%20photo%20folder.jpg)

7.
 ### verifying a created folder after using the sudo cmd
 - ![A verified created folder using sudo ls root](./img/7.%20verifying%20the%20folder%20created.jpg)

 8. 
 ### using the pwd to find the path of the current working directory
 - ![using pwd cmd to find the path to my curent working directory](./img/8.%20pwd.%20displaying%20the%20current%20working%20directory.jpg)

9. 
 ### The root directory is at the top of the linux file system denoted by a single slash (/)
 - ![A single slash denoting / at the top of the linux filesytem](./img/9.%20the%20root%20directory.jpg)

10.
 ### How linux organizes the filestructure from the root to various directories with specific purposes. typical examples below.
 - ![The /bin directory is a system directory that contains essential command binaries (programs)](./img/10.%20bin..%20essential%20user%20binary.jpg)

11. 
### The etc files where configuration files for the system can be found
 - ![the /etc is where configuration files for the system can be found](./img/11.%20etc%20configuration%20files.jpg)

12.
###  a home directory. the personal directory for users
 - ![/home is the personal directories for users](./img/12%20home%20directory.jpg).

13. 
### Showing the var data log
•⁠  ⁠![/var is the variable data like logs](./img/13.%20var%20directory.jpg)

14. 
### /usr bin. the secondary hierachy for user data
•⁠  ⁠![/usr is the secondary hierachy for user data. it contains users utilities and applications](./img/14.%20usr%20secondary%20hierachy%20for%20user%20data.jpg)

15. 
### The cd command is used to navigate through the linux files and directories.
•⁠  ⁠![using sudo cd / to navigate into the root filesystem](./img/15.%20%20cd%20command%20navigating%20the%20linux%20file%20directories.jpg)

16. 
### pwd checks to ensure we are in the root filesystem
•⁠  ⁠![using pwd to check we are in the root filesystem](./img/16.%20pwd.jpg)

17. 
### Using sudo ls -l to list files and directories in the root filesystem
•⁠  ⁠![using sudo ls -l to list files and directories on in the root filesystem](./img/17.%20ls%20-l.jpg)

18.
## side hustle task 1
### Creating  photo directory in the /home directory 
•⁠  ⁠![creating a directory called photos in home folder](./img/18.%20created%20photo%20directory%20in%20the%20home%20folder.jpg)

19.
### Creating 3 more directories in the created photo directory
•⁠  ⁠![Creating 3 more directories in the photos folder](./img/19.%20created%203%20more%20directories%20in%20the%20%20Photos%20folder.jpg)

20. 
###
•⁠  ⁠![navigating into one of the created folder img2](./img/20.%20Navigating%20into%20one%20of%20the%20created%20folder.jpg)

21.
### Showing the full path display on the screen
•⁠  ⁠![showing the full path where i'm in on the screen](./img/21.%20showing%20the%20full%20path%20wherte%20i'm%20in%20on%20the%20screen.jpg)

22. 
### The ls command. it's used to list files and directories . 
•⁠  ⁠![using ls followed by desired path to view files in the Downloads/ folder](./img/22.%20ls%20listing%20files%20and%20directories.jpg)

23. 
### using ls -r to list all files in the subdirectoriels
•⁠  ⁠![using ls -r to list all files in the subdirectoriesf](./img/23.%20ls%20-r%20listing%20all%20files%20in%20the%20subdirectories.jpg)

24. 
### using ls -a to  show hidden and visible files in the directory
•⁠  ⁠![using ls -a to show hidden and visible files in the directory](./img/24.%20ls%20-a%20showing%20hidden%20&%20visible%20files%20in%20the%20directory.jpg)

25. 
### using ls -lh to show the file sizes in an easily readable format e.g mb, gb & tb
⁠![using ls -lh to show the file sizes easily in readable format. e.g mb, gb & tb](./img/25.%20ls%20-lh%20showing%20file%20sizes%20in%20readale%20format%20(8).jpg)

### cat command; concatenate or cat is one of the most frequently used command in Linux. it list, combines & write files content to the standard output. i.e the terminal
26. 
### to run the cat command:  cat, filename and extension E.g using sudo cat 
![running the cat command](./img/26.%20running%20the%20cat%20command.jpg)

27. 
### os-release content being displayed
![Display of content of the os-release file. sudo cat /etc/os-release](./img/27.%20sudo%20cat%20displaying%20os-release%20content%20.jpg)

28. 
### cp command is used to copy files or directories & their content
![copying the Donald.txt from the /Documents directory to /Downloads directory](./img/28.%20copying%20Donald.txt%20from%20Documents%20directory%20to%20Downloads%20Directory.jpg)


29. 
### to copy file from source file (Downloads) to destination file l(Documents) dirmcectory.
![Copying a file from Downloads current directory to Documents](./img/29.%20copying%20multiple%20files%20from%20Downloads%20directory%20to%20Document%20Directory.jpg)

30. 
### file present in the destination documents directory
![File present in the destination documents directory](./img/30.%20The%20copied%20files%20present%20in%20the%20Documents%20directory.jpg)

31. 
### to copy an entire directory we pass the -R flag before typing the source directory. 
![Copied entire directory using -R flag from source directory to destination directory](./img/31.%20copying%20the%20entire%20Downloads%20directory%20into%20the%20Documents%20directory.jpg)

32. 
### mv command. it is used to move and rename files and directories
![renaming name.txt to Kelvin.txt using the mv command](./img/32.%20renaming%20name.txt%20to%20Kelvin.txt.jpg)

32(b). 
### mv command. it is used to move and rename files and directories
![moving files from Documents directory to Downloads directory](./img/32b.%20%20moving%20files%20from%20one%20directory%20to%20another.jpg)

33. 
### the rm files is used to delete files withing the directories
![the rm command is used to remove or delete a single file from. directory](./img/33.%20rm%20removing%20a%20single%20filename1.txt.jpg)

34. 
### To remove multiple folder names using the rm command
![rm is used to remove multiple filename as shown](./img/34.%20rm%20removing%20multiple%20files.jpg)

35. 
### rm with option -i prompts for confirmation before deleting a file
![The -i option propmt for confirmation before deleting a  file ](./img/35.%20rm%20-i%20prompting%20system%20confirmation%20before%20removal.jpg)

36. 
###
 ![The -f option does not prompt for confirmation before deleting a  file ](./img/36.%20name.txt%20forcefully%20removed%20using%20rm%20-f.jpg)

37. 
### 
![The -r option deletes files and directories recursively](./img/37.%20removing%20Donald.txt%20recursively.jpg)

38. 
### The touch command an empty file
![creating a web.html with the touch command](./img/38.%20touch%20creating%20web.html.jpg)

39. 

### The find command search for files within a specific directory and perform subsequent operations
![the find command searching for web.html in Documents directory](./img/39.%20using%20the%20find%20command%20to%20find%20Donald.txt.jpg)