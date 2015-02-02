Introduction
============

This list does not describe the current featureset of the script, this list describes the first version we will release. See it more a requirements document in form of a documentation :-)   
 
`ftd` allows to perform actions based on the forgettinGTD ruleset.
Call `ftd -h` to get some help.  
`ftd` supports following syntax:  

    ftd [-efhvV] ACTION <path to file(s)/folder(s)|#<index of task>|name of task>

Basics of forgettinGTD
======================

If you don't want or don't have the time to read the forgettinGTD ruleset, here are the basics in a very short fashion. We assume that you are familiar with the GTD terms:
* All your tasks are in a folder and file structure. Folders are your projects, files are your tasks or reference material.
* We allow projects and subprojects based on the folder structure therefore.
* Files can contain content and be of any filetype, we encode our taskrelevant information (context, donedate, ...) into the filename 
* We allow to work filebased or taskbased
* Filebased means, you can use wildcards, add more than one file in the commandline, use slashes to navigate your folder structure, ...
* Taskbased means, you search using ftd.sh for the tasks you want to perform an action on and then reference to a found task using either its index (by using the prefix #) or its name.
 
Parameters
==========

Parameters are optional and can be combined. They change the overall behaviour of the script.

    -c
      Color mode
    -f
      Forces actions without confirmation or interactive input
    -h
      Display a short help message; same as action "shorthelp"
     -p
       Plain mode turns off colors
     -e
       Emulates the actions taken by the script without doing any modification
     -v
       Verbose mode turns on confirmation messages
     -vv
       Extra verbose mode prints some debugging information 
       and additional help text
     -V
       Displays version, license and credits

Actions
=======

Actions are performed on the tasks and/or files which are mentioned in the subsequent commandline arguments. Also actions can have optional parameters.

Mark file or task as done
-----------------

    ftd done [-d] <path to file(s)/folder(s)|#<index of task>|name of task>

    Parameters (if no parameter is given, by default -d is used):
      -d DATE
      -date DATE
        Allows to set a done date. Use the format YYYY-MM-DD. Adding no date results in using the current.
      -n
      -nodate
        Supresses setting a closed date.

Examples:

    text.md

    ftd done text.md

    x 2015-02-24 text.md





    Remember the Milk

    ftd done -d 2014-05-30 "Remember the Milk"

    x 2014-05-30 Remember the Milk





    table.xls
    picture.png

    ftd done -nodate table.xls picture.png

    x table.xls
    x picture.png



Unmark files or tasks as done
-----------------------------

    ftd undone <path to file(s)/folder(s)|#<index of task>|name of task>

Examples:

    x mypicture.png
    x 2014-05-30 Remember the Milk
    yourpicture.png

    ftd undone *picture.png "x 2014-05-30 Remember the Milk" todo.task

    mypicture.png
    Remember the Milk
    yourpicture.png

## Tickle files or tasks until a certain event

    ftd tickler [-dDwmnp] <path to file(s)/folder(s)|#<index of task>|name of task>

    Parameters (if no parameter is given, by default -w is used):
      -d DATE
      -date=DATE
 	Sets the tickler to a given date in the format YYYY-MM-DD (default=7 days from today)
      -D NUMBER
      -days=NUMBER
 	Sets the tickler to the given number of days into the future. (default=1)
      -w NUMBER
      -weeks=NUMBER
 	Sets the tickler to the given number of weeks into the future. (default=1)
      -m NUMBER
      -months=NUMBER
 	Sets the tickler to the given number of months into the future. (default=1)
      -y NUMBER
      -years=NUMBER
 	Sets the tickler to the given number of years into the future. (default=1)
      -p FILE
      -predecessor=FILE
 	Sets the tickler until the matching file(s) are done.

Example(s):

    text.md

    ftd tickler text.md

    .2015-01-08 text.md

---

    picture.jpg

    ftd tickler -w 4 picture.jpg

    .2015-02-04 picture.jpg

---

    step 1
    step 2

    ftd tickler -p "step 1" "step 2"

    step 1 @id(2455)
    .@pre(2455) step 2



List tasks
----------

This action does not modify files, it only shows matching files.

    ftd list [OPTIONS] [CONTEXTS]

Example(s):

    text @Peter .md
    text2.md
    text3 @Peter.md

    ftd list Peter          

    text @Peter .md
    text3 @Peter.md

---

    text @Peter @web.md
    text1 @Peter.md

    ftd list Peter web

    text @Peter @web.md

Add context
-----------

Adds the given context to the file if not set so far. Separate multiple context to add by comma.

    ftd context [CONTEXT] [OPTIONS] <path to file(s)/folder(s)|#<index of task>|name of task>

Example(s):

    text.md

    ftd context Peter text.md

    text @Peter .md

---

    text.md

    ftd context Peter,web text.md

    text @Peter @web .md


Remove context
--------------

Deletes a context from the given file(s). Separate multiple context to add by comma.

    ftd uncont [CONTEXT] <path to file(s)/folder(s)|#<index of task>|name of task>



Verifies system
---------------

* Verifies ticklers and makes them actionsable if the tickler's event occured.  
* Checks for empty folders


    ftd check 


Example(s):

Given it is january, the 8th 2015.

    .2015-01-07 Task 2
    .2015-02-19 Task 3
    .pre(1234) Task 5
    Task 1
    x Task 4 id(1234)

    ftd check

    .2015-02-19 Task 3
    Task 1
    Task 2
    Task 5
    x Task 4   


Create new task
---------------

Moves the given file into the INBOX. If given file does not exist, a new one is created in INBOX.

    ftd inbox [FILE]


Example(s):

    ftd inbox "Hello World.txt"

    INBOX/Hello World.txt

---

    ~/text.md
    INBOX/

    ftd inbox ~/text.md

    ~/
    INBOX/text.md