Readings: Command Line Interface
Below you will find some reading materials and videos that support today’s topic and the upcoming lecture.

Reading
[Command Prompt: What it is and how to use it](https://www.lifewire.com/command-prompt-2625840)

What is the Command Prompt?
The Command Prompt is a text-based tool in Windows that lets you talk to your computer by typing commands. You can do lots of things with it, like managing files and folders, changing computer settings, and fixing network problems. It works by typing commands as words, and the computer does what you tell it. Windows also has another tool called Windows PowerShell, which is like a fancier version of the Command Prompt, especially for more advanced users and people who need to automate tasks on their computers. Both of these tools are useful for controlling your Windows computer.
How do I access the Command Prompt?

### What are some of the most commonly used commands?
## Windows Command Prompt Basic Commands

- **dir**: Lists the files and directories in the current directory.
- **cd**: Changes the current directory. For example, `cd C:\Users` would take you to the "Users" directory.
- **mkdir**: Creates a new directory. For example, `mkdir NewFolder` would create a directory named "NewFolder."
- **rmdir** or **rd**: Removes a directory. For example, `rmdir OldFolder` would delete a directory named "OldFolder."
- **del** or **erase**: Deletes a file. For example, `del myfile.txt` would delete a file named "myfile.txt."
- **copy**: Copies a file. For example, `copy file1.txt file2.txt` would make a copy of "file1.txt" named "file2.txt."
- **move**: Moves a file or directory. For example, `move file1.txt C:\NewLocation` would move "file1.txt" to the "NewLocation" directory.
- **ren** or **rename**: Renames a file or directory. For example, `ren oldname.txt newname.txt` would rename "oldname.txt" to "newname.txt."
- **type**: Displays the contents of a text file. For example, `type myfile.txt` would display the contents of "myfile.txt."
- **echo**: Displays text or writes text to a file. For example, `echo Hello, World!` displays "Hello, World!" on the screen, and `echo Hello, World! > output.txt` writes "Hello, World!" to a file named "output.txt."
- **cls**: Clears the Command Prompt window, providing a clean slate.
- **ipconfig**: Displays network configuration information, including IP addresses and network adapters.
- **ping**: Tests network connectivity to a specific host by sending ICMP echo requests. For example, `ping google.com` tests connectivity to Google's servers.
- **netstat**: Displays network statistics and active network connections.
- **tasklist**: Lists all currently running processes and their details.
- **taskkill**: Terminates a running process. For example, `taskkill /F /IM processname.exe` would forcefully terminate a process named "processname.exe."
- **systeminfo**: Provides detailed information about the computer's hardware and software configuration.

These are just a few of the many commands available in the Command Prompt. Each command often has additional options and parameters, which can be accessed by typing the command followed by `/?` to display the command's help documentation. This allows users to learn more about how to use a specific command and its available options.

What is Windows Power Shell?
## Windows PowerShell

Windows PowerShell is a robust command-line tool and scripting language created by Microsoft for advanced system management and automation tasks on Windows systems. It surpasses the traditional Command Prompt with features like cmdlets, which are simple commands that can be combined for complex tasks, making system administration easier.

PowerShell also functions as a scripting language, allowing you to automate tasks, and it processes data as objects, enhancing data manipulation. You can connect cmdlets using a pipeline, handle various system components, manage remote computers, extend its functionality with modules, and use the integrated development environment (ISE) for script creation.

What is Windows Terminal?
Windows Terminal is a free, feature-packed tool by Microsoft for Windows. It's like a turbocharged Command Prompt for developers and power users. It lets you have multiple command windows in one, customize its look and behavior, work with different command-line tools, and even use your computer's graphics card to make things smoother. It's language-friendly, accessible, and works well with Linux on Windows. You can grab it from Microsoft or GitHub, where it keeps getting better with updates. If you're into command lines, this is a must-have.

### References  
https://chat.openai.com/share/94cec32e-2eca-457e-8086-f00c8a6866ca  
https://www.lifewire.com/command-prompt-2625840