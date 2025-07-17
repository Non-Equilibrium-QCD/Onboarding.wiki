# Skills

## General

Alessandro Sciarra [Alessandro Sciarra's GitHub Repositories](https://github.com/AxelKrypton?tab=repositories) has slides for clean coding, Bash, C++, Git, etc.

## Bash/Terminal

General advice --help

Stop execution Ctrl+C

**ls ** -- Show content of directory | Useful options: -lh,-a

pwd -- prints the current working directory (pwd -P -- shows the physical path, resolving symbolic links)

cd -- Change the current directory to destination directory (e.g. cd /home; "cd .." -- go to the parent directory; "cd -" -- go back to the last visited directory)

mv -- Moves a file or folder to a given destination: mv [options] DIRECTORY DESTINATION  
You can also rename files in this way:                  mv old_file.txt new_file.txt 

mkdir -- creates a new directory/folder (e.g. "mkdir dataFiles" creates a directory called dataFiles)

scp -- similar to 'cp' command in a local system, 'scp' is used to transfer files or directories with a remote server.

`scp [options] source destination`

Here source/destination can be local (/path/to/file) or remote (user@host:/path). Common Options:

    * -r: Copy directories recursively.
    * -P [port]: Specify a custom SSH port (default: 22).

head -- shows the first 10 lines of a file (head -n 5 file.txt -- shows first 5 lines)

tail -- shows the last 10 lines of a file (analogous)

grep -- is a command to search for specific strings/words in a text file (e.g. say we have a file called "members.txt" which has the names and some info of our group's members, then "grep 'Schlichting' members.txt" returns the line with Sören's info)

cat -- is used to display file content `cat filename`.  If you want to edit it, try `vim` or `nano` instead.

**less** -- displays text and allows scrolling (arrow keys, page up/down, home/end) through a file or terminal output.  
Usage:  
Either directly pass a filename: `less big_file.txt`  
or pipe into the command: `cat big_file.txt | less`  
You can quit less by pressing `q`.  
Especially useful when used with other commands that have long output (for example `tar --help | less`).

rm -- Removes a single or multiple files:                         rm file1 file2 etc.   
You can also delete folders and all their components recursively: rm -r Folder/   
Be careful! This cannot be undone!

clear -- clears the terminal screen (Ctrl + L -- alternative shortcut to clear the screen)

source -- Load environment variables from the configuration file( source ~/.bashrc[in linux] or ~/.bash_profile[in MacOS] )

tar: The tar command (short for tape archive) is used to create, extract, and manage archive files.

`tar [options] [archive-file] [file or directory to archive]`
<head></head>
With options:

* -c |  Create a new archive
* -x |	Extract files from an archive
* -v |	Verbose mode (show progress)
* -f |	Specify the filename of the archive
* -z |  Compress the archive using gzip (.tar.gz or .tgz)

find -- searches for for files in the current directory, for example by part of their name (e.g. "find '.txt'" will show all text files in the current directory)

open (MacOs) (Soeren)

## C++

### Coding
-- Some Intro Stuff (Lisa)
useful for looking up basic commands: https://www.codecademy.com/resources/cheatsheets/language/c-plus-plus
that website also offers some free courses that can be helpful for beginners to learn basic skills in c++.

**Video Tutorials**  
* [This (german only) video series on Youtube](https://www.youtube.com/watch?v=ETAEYfSeDGc&list=PL58qjcU5nk8tzPn77IDRLpj_kL1IxmT_2) introduces the basics of C++ quite well. Skip through some of the first episodes if you do not want to use Microsoft Visual Studio (Visual Studio != Visual Studio Code).

### Compiling & Makefiles

**Compiling C++ code with `g++` (or `clang++`)**  
The compiler turns your C++ code into instructions that can be read by your computer.  
Under Linux and Mac, you should chose either `g++` or `clang++`. `clang++`'s error messages are more readable, but this group mainly uses `g++`. The flags and options are pretty much exactly the same, so that you could use the two compilers interchangeably. Just replace `g++` by `clang++` in the following examples and it *should* still work.  
Most arguments (including the input files) can be placed in any order, with a few exceptions (mentioned below).
```
g++ [options] input_file1 [input_file2 ...]
```

Common options:
* `-o <file>`
    * `file` will be the name of the generated output file (usually your program)
* `-O3`
    * the `-O<X>` option (where `X` can be `0`, `1`, `2`, `3` (recommended), `fast` and a few others) tells to compiler to optimize the program
    * use `-O0` or `-Og` when debugging
* `-Wall`, `-Wextra`, `-Wpedantic`
    * print warning messages for inaccuracies and possible mistakes in the code
    * all 3 recommended
* `-std=c++20`
    * specifies which C++ standard to use
    * you can replace `20` by `14` or `23` for example, but `20` is good in most cases
* `-l<library>`
    * use the library `library`
    * examples: `-lgsl` to use [gsl](https://www.gnu.org/software/gsl/), `-lcuba` for [cuba](https://feynarts.de/cuba/), etc.
    * these flags usually have to be placed to the right of input files
* `-L<directory>`
    * if a library (for example called `customlib`) is found at a non-standard location, set `directory` to that directory and then you can include the library with `-lcustomlib`
* `-I<directory>`
    * looks for header files (`.hpp` and `.h`) in `directory` and allows you to include them
    * has to be placed to the left of source files (`.cpp`) if those source files include files from `directory`
* `-fopenmp`
    * if using [OpenMP](https://www.openmp.org/resources/)

If you want to compile object files (`.o`) to link later, use the `-c` flag.  

You can use the glob operator `*` to compile and link multiple files into a program without listing them all manually. In this case, the glob operator looks for any filenames that end with `.cpp` in a folder named `src/`:
```shellscript
g++ -o program src/*.cpp
```

A more complete example:
```shellscript
g++ -o program src/*.cpp -lgsl -Lexternal-libs -lcuba -O3 -Wextra -Wall -Wpedantic
```
If you do not want to type and run this long command every time, see the next chapter.

**Makefiles and make**  
`make` is usually used to execute scripts from a Makefile to compile and build programs.  
When running `make`, it looks for a file named *Makefile* or *makefile* and then executes the commands in that file.  
Commands are specified (indented by tabs, not spaces) underneath their target (see below). Targets are also called rules.  
Run specific targets by giving the name as an argument: `make target` or `make some_other_taget`. If no target is specified, `make` will just run the first target in the file.

A simple Makefile that builds an executable named *program* from C++ code could look like this:
```Makefile
target:
	g++ -o program src/*.cpp
```
Just running `make` or `make target` would build the entire program without having to type the `g++ [...]` command every time.

You can run more or less any available command, for example to make directories that will be needed by the program (see example below).  

A more thorough example could then look like this:
```Makefile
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
Try `make is_one INPUT=1` and `make is_one INPUT=anything`. This lets you pass values to the script by giving a variable a value, in this case the variable `INPUT` (name can be anything).


### Running code & executing scripts
To run your program (that we just built as explained in the sections above) under Linux (for example in WSL) and MacOS, you simply need to execute this (assuming that `program` is in the current directory):
```shellscript
./program
```
If you frequently run bash scripts, you should also look up on the "shebang". Just google for "bash script shebang". You can then also execute these scripts with `./script`. (This is also possible with python scripts.)  
_Note: The file needs to be executable for this to work. Look up "linux/macos permissions". C++ programs will automatically be set to be executable by `g++/clang++`, but you might need to manually do that for scripts by executing `chmod +x script`._


## cuba integration library (installation)
This works on Linux, and should also work on MacOS, but please correct this (or let someone know) if something does not work.  

Install the numerical-integration library cuba as is explained in the following. You will then be able to include cuba header files in your C/C++ code with `#include <cuba.h>` and compile with the `-lgsl` flag.
1. Go to [feynarts.de/cuba](https://feynarts.de/cuba) and download the most current tarball (or click this to download directly: [version 4.2.2](https://feynarts.de/cuba/Cuba-4.2.2.tar.gz)).  
    _Note: The following steps will be done for version `4.2.2` as an example but you should use the most recent one available, if there are newer ones._

2. _(optional)_ Verify the downloaded file:  
    ```
    md5sum Cuba-4.2.2.tar.gz
    ```
    This should print `a92897343027893ba2ec40dc15558b32 Cuba-4.2.2.tar.gz` for version `4.2.2`, as shown on the above-mentioned website.  
    _Note: Different versions of cuba will, of course, show different hashes (the sequence of numbers and letters). With most open-source programs, these will be shown on the website that you download from._  

3. Unpack and unzip the file:
    ```
    tar -xf Cuba-4.2.2.tar.gz
    ```

4. There should now be a directory with the name `Cuba-4.2.2`. Change into it:
    ```
    cd Cuba-4.2.2
    ```

5. Let cuba configure itself based on your system:
    ```
    ./configure
    ```

6. Actually install cuba:  
    Installing globally will require `root`-user privileges as some files will be copied to directories that normal users only have read-access to.
    ```
    sudo make install
    ```


## Gnuplot

[Documentation with Demos](https://gnuplot.sourceforge.net/demo_6.0/)

Example script:

```gnuplot
# Reset the session to clear any previous settings
# Set the terminal to display the plot
reset session
set terminal qt 1
#set terminal wxt 1 # use this in Windows

# Initial values for the parameters of the linear fit
m = -0.0004
b = 7
f(x) = m*x + b

# Fit the linear model to the log-transformed data (log of y-values)
fit [300:11000] f(x) "FreqCounts1.dat" u 1:(log($2)) via m, b

# Set labels and ranges for the plot of the logarithmic data
set xlabel "Zerfallszeit [ns]"
set ylabel "log(Anzahl Zerfälle)"
set xrange [-400:20400]
set yrange [9:15]
set xtics 2000
set mxtics 2
set grid

# Plot the data with log transformation of the y-values
plot "FreqCounts1.dat" u 1:(log($2)) lc rgb "blue" pt 2 title "Daten"
rep [300:11000] f(x) lc rgb "red" title "Linearer Fit"
rep [11000:20000] f(x) dt 3 lc rgb "red" notitle

# Output the plot as a PDF
set terminal pdf size 15cm, 10cm enhanced font "Arial, 12"
set output "vertlog.pdf"
rep
set output

# Open a second terminal for the exponential fit
set terminal qt 2
#set terminal wxt 2 # use this in Windows

# Define the exponential decay function using parameters derived from the linear fit
c = exp(b) 
d = -m     
f_exp(x) = c * exp(-d * x)

# Fit the exponential model to the non-logarithmic data, using errors (column 3)
fit f_exp(x) "FreqCounts1.dat" using 1:2:3 via c, d

# Set labels and ranges for the exponential fit plot
set xlabel "Zerfallszeit [ns]"
set ylabel "Anzahl Zerfälle"
set xrange [-400:20400]
set yrange [0:1.5e6]
set xtics 2000
set mxtics 2
set grid

# Plot the non-log data with error bars and the exponential fit
plot "FreqCounts1.dat" using 1:2:3 with ye lc rgb "blue" pt 2 title "Daten", \
     f_exp(x) lc rgb "red" title "Exponential Fit"

# Output the plot as a PDF
set terminal pdf size 15cm, 10cm enhanced font "Arial, 12"
set output "exp_fit.pdf"
rep
set output
```

Outputs

![grafik](https://github.com/user-attachments/assets/14bc359f-2d17-4af8-9a4c-e31b0ed1a25f)
![grafik](https://github.com/user-attachments/assets/06b008f4-9ba1-4dc6-86f4-2a7f99d03bfc)

Example bash script that creates a plot script:

```bash
### This bash script creates a plot script to be executed by gnuplot and then executes it ###

#making sure there's no old version to clash what's going to be put into the plot script
rm gnuplotScript.plot

#setting different constants needed for the plot, these parameters are the same for all data files
gamma=0.1
mSqr=-4.811
T=1.0


#defining the different point types for different system sizes N
pointType[32]=2
pointType[48]=3
pointType[64]=4
pointType[96]=5
pointType[128]=6
pointType[256]=7


#List of parameters J and N for which data will be plotted
J[1]=0.5
N[1]=32	
J[2]=0.5
N[2]=64
J[3]=0.2
N[3]=32
J[4]=0.2
N[4]=64
J[5]=0.05
N[5]=64
J[6]=0.05
N[6]=128
J[7]=0.02
N[7]=64
J[8]=0.02
N[8]=128
J[9]=0.005
N[9]=64
J[10]=0.005
N[10]=128
J[11]=0.002
N[11]=64
J[12]=0.002
N[12]=128
J[13]=0.0005
N[13]=64
J[14]=0.0005
N[14]=128
J[15]=0.0005
N[15]=256
J[16]=0.001
N[16]=64	
J[17]=0.001
N[17]=128
J[18]=0.0002
N[18]=128
J[19]=0.0002
N[19]=256
J[20]=0.0001
N[20]=128
J[21]=0.0001
N[21]=256

paramListStart=1
paramListEnd=21

#some setup for the plot, labels, name and type of the output file, etc	
echo "reset " >> gnuplotScript.plot
echo "set encoding utf8" >> gnuplotScript.plot
echo "set autoscale" >> gnuplotScript.plot
echo "set auto" >> gnuplotScript.plot
echo "set key horizontal outside t c" >> gnuplotScript.plot
echo "set term png font 'arial,20' nocrop enhanced size 1200,800" >> gnuplotScript.plot
echo "set xlabel 't/a_s'" >> gnuplotScript.plot
echo "set pointsize 1.5" >> gnuplotScript.plot
echo "set output 'plots/rhoPiLogx.png'" >> gnuplotScript.plot
echo "set log x" >> gnuplotScript.plot
echo "set xr [0.1:1000]" >> gnuplotScript.plot


#color scale
# start value for H
##PURPLE## echo "h1 = 270/360.0" >> gnuplotScript.plot
echo "h2 = 0/360.0" >> gnuplotScript.plot
# end value for H
##PURPLE## echo "h2 = 300/360.0" >> gnuplotScript.plot
echo "h1 = 270/360.0" >> gnuplotScript.plot
# creating the palette by specifying H,S,V
echo "set palette model HSV functions (1-gray)*(h2-h1)+h1,1,0.68" >> gnuplotScript.plot
#echo "unset cbtics" >> gnuplotScript.plot
echo "set logscale cb" >> gnuplotScript.plot

#some labels in the plot
echo "set label 7 at screen 0.2,0.8 'Model G'  font 'Arial,30'" >> gnuplotScript.plot
echo "set label 2 at screen 0.92,0.92 'J'" >> gnuplotScript.plot
echo "set label 8 at screen 0.2,0.9 'ρ_π'  font 'Arial,30'" >> gnuplotScript.plot

### HERE THE ACTUAL PLOTTING BEGINS ###

#invisible plot, start of the plot command	
echo -n "p 1/0 notitle ," >> gnuplotScript.plot

#invisible plots, to show which point type corresponds to which system size N
for N in 32 64 128 256
do
	echo -n " '+' u 1:(1/0) pt ${pointType[${N}]} lc 0 t 'N=${N}' ," >> gnuplotScript.plot
done

#plotting the actual data
for paramSet in $(seq ${paramListStart} ${paramListEnd})
do	
	N=${N[${paramSet}]}
	J=${J[${paramSet}]}
	
	echo -n " 'dataFiles/RhoAvgN${N}g${gamma}mSqr${mSqr}J${J}T${T}' every 5 u 1:((\$4 + \$6 + \$8)/3.0):(sqrt(\$5**2+\$7**2+\$9**2)/ 3.0):(${J}) w ye pt ${pointType[${N}]} lc palette notitle, " >> gnuplotScript.plot			
done 	

#invisible plot to not have a trailing "," in the plot command	
echo "1/0 notitle" >> gnuplotScript.plot

#run the plot script and then remove it
gnuplot gnuplotScript.plot
rm gnuplotScript.plot
```

![image](https://github.com/user-attachments/assets/6525131f-f8e8-42af-85b7-a29c87b747f4)

You can download the [folder](https://github.com/Non-Equilibrium-QCD/Onboarding/tree/main/Skills/gnuplotFromBashScriptDemo) including the data files to recreate this plot.

## Python

Data Management

For importing data from files and general mathematical operations, we recommend to use NumPy and NumPy Arrays. Simple examples and a beginner's guide can be found in the [Numpy Documentation](https://numpy.org/doc/stable/)

Plotting

For a large library of plotting examples, see the [Matplotlib Documentation](https://matplotlib.org/stable/gallery/index.html)

Scientific computing

[SciPy](https://docs.scipy.org/doc/scipy/tutorial/index.html#user-guide) has routines for numerical Fourier transforms, integration, interpolation, linear algebra, optimization, statistics, etc.

Example script:

```python
import numpy as np
import scipy.optimize as opt
import matplotlib.pyplot as plt

# Generate synthetic data
np.random.seed(0)
x_data = np.linspace(0, 10, 20)
y_data = 2.5 * x_data + 1.0 + np.random.normal(scale=2.0, size=x_data.shape)
y_errors = np.abs(np.random.normal(scale=1.0, size=y_data.shape)) + 0.5  # Random errors with a minimum value

# Save data to file
np.savetxt("data.txt", np.column_stack((x_data, y_data, y_errors)))

# Load data from file
data = np.loadtxt("data.txt")
x_data = data[:, 0]
y_data = data[:, 1]
y_errors = data[:, 2]

def linear_model(x, a, b):
    return a * x + b

# Initial parameter estimates
p0 = [1.0, 1.0]

# Fit the data using scipy's curve_fit
params, covariance = opt.curve_fit(linear_model, x_data, y_data, sigma=y_errors, absolute_sigma=True, p0=p0)
a_fit, b_fit = params
errors = np.sqrt(np.diag(covariance))
a_err, b_err = errors

# Print fit parameters
print(f"Fitted parameters: a = {a_fit:.2f} ± {a_err:.2f}, b = {b_fit:.2f} ± {b_err:.2f}")

# Generate fitted line
x_fit = np.linspace(0, 10, 1000)
y_fit = linear_model(x_fit, a_fit, b_fit)

# Plot the data with error bars and the fitted line
plt.errorbar(x_data, y_data, yerr=y_errors, fmt='o', label='Data', color='red', capsize=5)
plt.plot(x_fit, y_fit, label='Fit', color='blue')
plt.xlabel('x')
plt.ylabel('y')
plt.legend()
plt.title('Linear Fit using scipy.optimize')
plt.show()
```

Output:
```
Fitted parameters: a = 2.27 ± 0.08, b = 3.15 ± 0.50
```
![grafik](https://github.com/user-attachments/assets/7e8d1e86-af10-4a9e-81e7-ec6611c652e2)

## Cluster PC2

### Documentation

Refer to the documentation:  
https://portal.pc2.uni-paderborn.de/documentation

It describes how the cluster works in general and also has examples for how to run jobs on it. Reading it more or less in its entirety is highly recommended.
