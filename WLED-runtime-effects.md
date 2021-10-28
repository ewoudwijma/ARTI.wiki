# Runtime effects

Runtime effects are effects which are not hard coded but specified by a file (program file).
The big advantage of this is that effects are not limited by what is made by WLED programmers but anybody can create effects without releasing a new version of WLED.

# How it works

Program files are uploaded to the file system of WLED and after you select a runtime effect, the file is opened and it’s content is examined and executed. If you want to change the effect, you change the file and upload and run it again. 

The program file contains commands which adhere to a standard. These commands are specified in a definition file and contains commands like renderFrame, setPixelcolor, for loops etc. By this we can create and further develop our own WLED language. There can exist multiple definition files, a program file always adheres to one definition file. Another definition file can be created if you want to run commands in another language.

# User interface

As this is new functionality the existing WLED user interface is used. In the future changes can be made to make things easier.

WLED sr 0.13bx should be used. Bins can be downloaded here (or compile…)

program files and definition files are uploaded using /edit. The definition file wled.json and wled1.wled should be uploaded at minimal (you can find them here)
One new effect is created called ‘Runtime effect’
The name of the segment of this effect should be the same as the program file (without .json) you want to run, if no name is given the default effect wled1(.json) will be used 

# Current status
Only 1 segment
No sliders
Crash if selected again (code review needed)
Develop step by step

# How it works in detail
arti

# More
Sr vs ac
Presets.json
