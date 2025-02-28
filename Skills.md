# Skills

Alessandro Sciarra [Alessandro Sciarra's GitHub Repositories](https://github.com/AxelKrypton?tab=repositories) has slides for clean coding, Bash, C++, Git, etc.

## Bash/Terminal

General advice --help

Stop execution Ctrl+C

**ls ** -- Show content of directory | Useful options: -lh,-a

pwd -- prints the current working directory (pwd -P -- shows the physical path, resolving symbolic links)

cd (Jie) -- Change the current directory to destination directory (e.g. cd /home; "cd .." -- go to the parent directory; "cd -" -- go back to the last visited directory)

mv (Cedric)

mkdir (Freddy)

scp (Baochi)

head -- shows the first 10 lines of a file (head -n 5 file.txt -- shows first 5 lines)

tail -- shows the last 10 lines of a file (analogous)

grep (Freddy)

cat (Baochi)

**less** -- displays text and allows scrolling (arrow keys, page up/down, home/end) through a file or terminal output.  
Usage:  
Either directly pass a filename: `less big_file.txt`  
or pipe into the command: `cat big_file.txt | less`  
You can quit less by pressing `q`.  
Especially useful when used with other commands that have long output (for example `ls --help | less`).

rm (Cedric) -- Be careful! It is really gone.

clear -- clears the terminal screen (Ctrl + L -- alternative shortcut to clear the screen)

source (Jie) -- Load environment variables from the configuration file( source ~/.bashrc[in linux] or ~/.bash_profile[in MacOS] )

tar: The tar command (short for tape archive) is used to create, extract, and manage archive files.

`tar [options] [archive-file] [file or directory to archive]`
<head></head>
With options:

* -c |  Create a new archive
* -x |	Extract files from an archive
* -v |	Verbose mode (show progress)
* -f |	Specify the filename of the archive
* -z |  Compress the archive using gzip (.tar.gz or .tgz)

find (Freddy)

open (MacOs) (Soeren)

## C++

### Coding
-- Some Intro Stuff (Lisa)


### Compiling & Makefiles

**`g++`** Should we add a section about g++ as well?

**Makefiles and make**  
`make` is usually used to execute scripts from a Makefile to compile and build programs.  
When running `make`, it looks for a file named *Makefile* or *makefile* and then executes the commands in that file.  
Commands are specified (indented by tabs) underneath their target (see below).  
Targets are also called rules.  
Run specific targets by giving the name as an argument: `make target` or `make some_other_taget`.  

A simple Makefile that builds a C++ executable named *program* could look like this:
```
target:
	g++ -o program src/*.cpp
```
Just running `make` or `make target` would build the entire program without having to type the `g++ [...]` command every time.

You can run more or less any available command, for example to make directories that will be needed by the program (see example below).  

A more thorough example could then look like this:
```
# comments with hash symbol

# variables that can be accessed later
CXX = g++
CXXFLAGS = -Wextra -O3

programname = program
# glob operator * also works
SRC = src/*.cpp

# if statements
ifeq ($(INPUT), 1)	# meaning if INPUT == 1
	TEXT=INPUT is 1
else
	TEXT=INPUT is not 1
endif


all: setup print_something build	# a target's dependencies are specified after the colon in the same line
# you can also specify no commands
# running "make all" would just run the dependencies (other targets)

setup:
	 mkdir -p data			# run commands, for example mkdir

print_something:
	echo 'Commands without a @ will be printed themselves when executed, as well as their output'
	@echo 'Here, we only see the output because we prepended a @'

build:
	$(CXX) -o $(programname) $(SRC) $(CXXFLAGS)  # accessing the variables defined above

is_one:
	@echo $(TEXT)
```
Also read up on dependencies and `.PHONY`.  
Try `make is_one INPUT=1` and `make is_one INPUT=anything`. This lets you pass values to the script by giving a variable a value, in this case the variable INPUT (name can be anything).  
*Note:* Copying this script from the browser might not work because commands need to be indented with tabs (not spaces) and the browser might display tabs as spaces.

## Gnuplot

-- Freddy, Jens

## Python

For a large library of plotting examples, see the [Matplotlib Documentation](https://matplotlib.org/stable/gallery/index.html)

## Cluster PC2
