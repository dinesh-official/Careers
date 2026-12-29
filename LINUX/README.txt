Short Cuts
----------

CTRL+ R = search with history 

sudo !! = running the previous cmd with sudo

!& = last word of your previous command 

cd - = switch between last 2 locations (path)

alias = custom shortcut name for your comments 

grep -rni "" . = search the text in all files 

du -sh * | short -h = find large size file 

tail -f = watch live logs

rsync -avh --progress = copy only the changed part by comparing both files





Basic commands 
--------------

Managemental commands 
----------------------


Linux File System
-----------------

/
├── bin
├── boot
├── dev
├── etc
├── home
│   ├── user1
│   └── user2
├── lib
├── lib64
├── media
├── mnt
├── opt
├── proc
├── root
├── run
├── sbin
├── srv
├── sys
├── tmp
├── usr
│   ├── bin
│   ├── lib
│   ├── local
│   ├── sbin
│   └── share
└── var
    ├── cache
    ├── log
    ├── mail
    └── tmp

/bin  ( Binary )  => Binaries for the basic Linux commands.
/sbin ( System Binary ) => Binaries for commands used for system maintenance and administrator tasks.
/root ( Root user's personal space ) => Root user's storage space

/var  ( Variable ) => Files that change frequently are placed here, like logs and caches
/etc  ( System configuration files ) => 

/lib  ( Library ) => All the common code will be present here 

/opt  ( opt ) => Optional software and third-party applications are installed here 

/usr  ( Unix system resources ) => Which is installed using the package manager is stored here 

/tem  ( Temporary ) => Temporary files are created here by the applications ( !these files will be gone after the reboot )


If a device is attached, it will be connected using /dev, and the files will be accessed by the user using the /media mount point  

/dev   ( Device ) => Linux system will access the device /dev/sda (printer, drive, etc.)

/media ( ) => User accesses these files using this dir. Linux by default mounts to this point  

/mnt   ( mount ) => Traditionally used for manually mounting filesystems



/proc  ( Process Filesystem ) => Information about running processes and kernel information 

/boot => Bootloader & Kernal related files 

/etc => System configuration files 
/home => Users' home directory and all user storage 




