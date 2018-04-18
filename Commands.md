
## Java Virtual Machine Process Status Tool

###### jps [ options ] [ hostid ]

**`jps -l`**
* lists java processes with names

**`jps -l | sort -k2`**
* lists java processes with names, sorting alphabetically by the second column of data(app name)

**`jps -m`**
* outputs the arguments passed to the main method

**`jps -v`**
* outputs the arguments passed to the JVM through the flags file

## Check current processes

**`ps -o etime= -p "$$" `**
* displays the time the process with PID "$$" has been running

**`lsof -i :xxxx`**
* displays who is using Port xxxx

**`lsof | awk 'NR==1'`**
* displayes what each column means on lsof



