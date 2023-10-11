Rodolfo Gonzalez 
10-11-2023
### This Topic is related to what I am studying because it talks about using tool for automation.

Readings: Installing Virtualbox with Linux Terminal
Below you will find some reading materials and videos that support today’s topic and the upcoming lecture.
Reading
[Linux command line for beginner](https://ubuntu.com/tutorials/command-line-for-beginners#1-overview): Read parts 1-3. The rest is a how-to guide; skim as time allows.
[Ubuntu TUtorials](https://ubuntu.com/tutorials/command-line-for-beginners#3-opening-a-terminal)

### Explain the terms “shell,” “terminal,” “cli,” and “command prompt.” Why are these still used today when we have graphical interfaces?
-1 Shell-A shell is a program that serves as a user interface to interact with the operating system through text-based or graphical commands. Common Unix-like shells are Bash, Zsh, and C shell, while Windows uses CMD and PowerShell as command shells. 
-2 A terminal is a program or hardware device that lets users interact with a computer's shell. In modern computers, a "terminal" usually refers to software miming old-school terminal functionality, offering a text-based interface for users to input and execute commands interpreted by the shell.
-3 A CLI is a means of interacting with a computer or software through text commands. Users type specific commands with arguments and options to perform tasks. CLI tools are often scriptable, allowing for automation and batch processing of tasks. CLI is especially popular among developers, system administrators, and power users for its efficiency, scripting capabilities, and time-saving.
-4 Command Prompt" is a term often associated with Microsoft Windows operating systems. It refers to the Windows command-line interface where users can execute commands and access various system utilities and tools. Command Prompt is a specific instance of a shell used on Windows systems.

### What are the commands to change directories, list the file’s contents, and rename/move files?
# Shell
## Changing Directories
### Unix-like Systems (e.g., Linux, macOS)
Command: `cd`
Example: `cd /path/to/directory` will change to the specified directory.

### Windows (PowerShell)
Command: `cd` or `Set-Location`
Example: `cd C:\Path\To\Directory` or `Set-Location -Path C:\Path\To\Directory`.

## Listing File Contents
### Unix-like Systems (e.g., Linux, macOS)
Command: `ls`
Example: `ls` will list the files and directories in the current directory.

### Windows (PowerShell)
Command: `Get-ChildItem` or `gci`
Example: `Get-ChildItem` or `gci` will list the files and directories in the current directory.

## Renaming/Moving Files
### Unix-like Systems (e.g., Linux, macOS)
Command: `mv`
Example: `mv oldfile.txt newfile.txt` will rename `oldfile.txt` to `newfile.txt`.

### Windows (PowerShell)
Command: `Rename-Item` or `Move-Item`
Example for renaming: `Rename-Item -Path oldfile.txt -NewName newfile.txt`
Example for moving: `Move-Item -Path file.txt -Destination C:\Destination\Directory`

# Terminal
A terminal is a hardware device or software program that allows users to interact with a computer's shell. It provides a text-based interface for running shell commands. The commands for changing directories, listing file contents, and renaming/moving files are the same as those in the shell.

# CLI (Command Line Interface)
A CLI is a text-based user interface for interacting with a computer or software. It includes the use of commands to perform various tasks. The commands for changing directories, listing file contents, and renaming/moving files are the same as those in the shell.

# Command Prompt
The command prompt is a specific CLI provided by Microsoft Windows. Here's how to perform common tasks in the Windows Command Prompt:

## Changing Directories
Command: `cd`
Example: `cd C:\Path\To\Directory` to change to the specified directory.

## Listing File Contents
Command: `dir`
Example: `dir` will list the files and directories in the current directory.

## Renaming/Moving Files
Command for renaming: `ren`
Example: `ren oldfile.txt newfile.txt`
Command for moving: `move`
Example: `move file.txt C:\Destination\Directory`

### What are relative and absolute paths? What is special about starting with a ~ (tilde) or a ‘/’ character in the path?
# Relative Paths vs. Absolute Paths

Relative paths and absolute paths are used to specify the location of files and directories in a file system. They are important in various computing tasks, including using command-line interfaces and writing code.

## Relative Paths

Relative paths describe the location of a file or directory relative to your current working directory. They start from where you are right now.

- They don't begin with a root directory marker (e.g., / on Unix or drive letters like C:\ on Windows).
- Instead, they use references like ".." to move up one directory level and directory or file names to move down from your current position.

### Examples:
- `./file.txt`: This means the file.txt is in your current directory.
- `../parent-directory/file.txt`: It goes up one directory level, then into the "parent-directory" to find file.txt.
- `../../grandparent-directory/file.txt`: It moves up two directory levels and into the "grandparent-directory" to locate file.txt.

## Absolute Paths
Absolute paths provide the complete path from the root directory of the file system to the target file or directory. They offer an unambiguous way to locate a file or directory, regardless of your current working directory.

- Absolute paths typically start with a root directory marker, like "/" on Unix or a drive letter and ":" on Windows (e.g., C:\).
- They give a full and fixed reference to a location in the file system.

### Examples:
- `/home/user/documents/file.txt` (Unix-like): This is an absolute path starting from the root directory, specifying the full path to file.txt.
- `C:\Users\User\Documents\file.txt` (Windows): This is an absolute path on a Windows system, starting from the C:\ drive.

### Explain what Linux is, using anything except English.
Linux es un sistema operativo de código abierto basado en el núcleo Linux. Se utiliza ampliamente en todo el mundo para una variedad de aplicaciones, incluidos servidores, sistemas integrados y computadoras personales. Se le conoce por su estabilidad, seguridad y flexibilidad. Ofrece una amplia variedad de distribuciones, cada una adaptada a necesidades específicas. Linux cuenta con el respaldo de una amplia comunidad de desarrolladores y usuarios que contribuyen a su continuo desarrollo. Además, Linux es un sistema operativo versátil que se puede personalizar para satisfacer las necesidades individuales de los usuarios.

References;
https://chat.openai.com/share/99c24b88-cc96-4e85-8ffd-d275e41f3c3e
https://ubuntu.com/tutorials/command-line-for-beginners#3-opening-a-terminal

