# FAT32 File System Utility

The aim of this project is to provide you with a comprehensive understanding of basic file-system design and implementation by working with the FAT32 file system. Throughout this project, you will delve into the intricacies of the FAT32 file system, including its cluster-based storage, FAT tables, sectors, and directory structure.

Your primary task will be to design and implement a user-space, shell-like utility capable of interpreting FAT32 file system images. This utility should allow users to manipulate the given file system image using basic commands without compromising its integrity. It is crucial to ensure that the file system image remains uncorrupted throughout the execution of the program.

To achieve this, your program must adhere to several objectives. Firstly, it should possess a comprehensive understanding of the fundamental commands required to manipulate the file system image. Secondly, it must exhibit robustness by handling various errors that may occur during its execution. Whenever an error arises, the program should provide descriptive error messages to assist users in troubleshooting. Furthermore, the program should continue running smoothly, leaving the file system's state unchanged, even in the presence of erroneous commands or data.

To promote good modular coding design, it is essential to implement each file system command using separate functions. This approach will enhance the program's modularity, readability, and maintainability. For example, the "write" command might require multiple shared lookup functions, an update directory entry function, and an update cluster function. By organizing the code into distinct functions, you will achieve a more structured and efficient implementation.

Throughout the project, you can validate the integrity of the image file by utilizing tools such as Hexedit and mounting it with the loop back option. These techniques will help ensure the accuracy and reliability of your program.

By undertaking this project, you will gain practical experience in working with file systems and develop a solid foundation in understanding the intricacies of the FAT32 file system.
## Group Members
- **John Wibert**: jnw22c@fsu.edu
- **Robert Began**: rgb23a@fsu.edu
- **Armani Ruiz**: arj22c@fsu.edu
## Division of Labor

### Part 1: Mounting the Image
- **Responsibilities**: User can mount the image file. Error handling included. (Info and Exit commands)
- **Assigned to**: John Wibert

### Part 2: Navigation
- **Responsibilities**: User can navigate the image file. (cd and ls commands)
- **Assigned to**: John Wibert

### Part 3: Create
- **Responsibilities**: Implemented the mkdir and creat commands to create new directories and empty files, including cluster allocation and the "." and ".." entries. Wrote the shared helpers in fsutil.c. Included checks for duplicate and invalid names.
- **Assigned to**: Robert Began

### Part 4: Read
- **Responsibilities**: Implemented the open, close, lsof, lseek, and read commands using an open file table that tracks each file's mode, offset, and path. Included checks for invalid modes, unopened files, directories, and offsets past the end of the file
- **Assigned to**: Robert Began

### Part 5: Update
- **Responsibilities**: Implemented write and mv commands, allowing users to modify file contents, dynamically extend cluster chains, and rename or move files and directories while preserving their data and metadata.
- **Assigned to**: Armani Ruiz

### Part 6: Delete
- **Responsibilities**: Implemented the rm and rmdir commands, allowing users to remove files and empty directories by marking directory entries as deleted and reclaiming their allocated FAT32 clusters. Included validation to prevent deletion of open files, nonempty directories, and special directory entries.
- **Assigned to**: Armani Ruiz

## File Listing
```
filesys/
│
├── src/
│ ├── create.c
│ ├── delete.c
│ ├── fat32.c
│ ├── fsutil.c
│ ├── lexer.c
│ ├── main.c
│ ├── openfile.c
│ └── update.c
│
├── include/
│ ├── create.h
│ ├── delete.h
│ ├── fat32.h
│ ├── fsutil.h
│ ├── lexer.h
│ ├── openfile.h
│ └── update.h
│
├── README.md
└── Makefile
```
## How to Compile & Execute

### Requirements
Need fat32.img file.
Run "make" from the root, then ./filesys (path_to_fat32.img)
