## What is a Shell Script ?

  * A shell script is a file containing a series of commands that the shell (command-line interpreter) executes. It allows you to automate repetitive tasks, manage system operations, and handle complex workflows.

## Creating a Shell Script

To create a shell script:

  * Open a text editor (like nano, vi, or gedit).

  * Write your commands.

 * Save the file with a .sh extension (e.g., myscript.sh).

## Basic Syntax

  * Shebang: The first line of a shell script is usually a shebang (#!) followed by the path to the shell. 

  * For example, **#!/bin/bash** specifies that the script should be run with the Bash shell.

`#!/bin/bash`

`echo "Hello, World!"`

  * Comments: Comments begin with #. They are ignored by the shell.
`#`

  * variables: Variables are used to store data. Define a variable by assigning a value without spaces around the **=** sign.

`name="John"`

`echo "Hello, $name!"`

  * Commands: Commands are executed in sequence. You can use built-in commands like echo, ls, cd, and mkdir.

`echo "Listing files:"`

`ls`

  * Control Structures: Shell scripts support conditional statements and loops.

      * Conditional Statements (if)

            if [ "$name" == "John" ]; then

                 echo "Hello, John!"

            else
      
                echo "Hello, stranger!"

            if



   * Loops (for, while):

    for i in 1 2 3; do

        echo "Number $i"

    done


    count=1

    while [ $count -le 3 ]; do

        echo "Count $count"

        count=$((count + 1))

    done

## Making a Script Executable

After creating the script, you need to make it executable. Use the chmod command:

`chmod +x myscript.sh`

Run the script with:

`./myscript.sh`

## Basic Commands in Shell Scripts

`echo`: Outputs text to the terminal.

`read`: Reads input from the user.

`cp, mv, rm`: Copy, move, and remove files, respectively.

`grep`: Searches for patterns in files.

`awk, sed`: Text processing tools.

`$?`: last command execution result

    0: success

    1: General error

    130: Terminated by ctrl + c

    127: Command not found

## Using Functions

You can define functions in a shell script to organize and reuse code.

    my_function() {

       echo "This is a function"

    }

    my_function

## Error Handling

Use `exit` to end the script with a status code, and trap to handle errors or cleanup.

`trap 'echo "An error occurred. Exiting..."; exit 1;' ERR`

## Debugging

Use `-x` option to debug scripts, which prints each command before executing it.

`bash -x myscript.sh`











