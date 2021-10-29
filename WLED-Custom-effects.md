!!! THIS PAGE UNDER CONSTRUCTION !!!

# Custom effects

Custom effects are effects which are not hard coded in the WLED repository but specified by a file (program file).

The big advantage of this is that effects are not limited by what is made by WLED programmers but anybody can create effects without releasing a new version of WLED.

A disadvantage is that the file needs to be loaded, examined and then run in real time. This takes more time then coding it directly into the WLED code.

Another disadvantage is that this software is currently (November, 2021) 'experimental' meaning that it has just been released and is not finished by far. But it is open source so everybody can help to develop this further ;-)

# How it works

Program files are uploaded to the file system of WLED (/edit) and after selecting effect 'Custom effect ֍', the file is opened, it’s content is examined and executed. If you want to change the effect, you change the file and upload and run it again.

The programfile contains structures like if statements, for loops, assignments, calls (e.g. renderFrame) etc., commands like setPixelcolor and variables like ledCount. Examples can be found [here](https://github.com/ewoudwijma/ARTI/tree/main/Examples).

# User interface

As this is new functionality the existing WLED user interface is used without modifications. In the future changes can be made to make things easier. Currently, Custom effects are build in WLED Soundreactive, latest dev version. See [here](https://github.com/MoonModules/WLED/wiki/Hardware#software) how to compile or install a precompiled bin. (REMARK: Not available yet!!)

The following steps are needed to run a Custom effect:

* Upload files to /edit: The definition file wled.json and default.wled should be uploaded at minimal (you can find them [here](https://github.com/ewoudwijma/ARTI))
* Upload this presets.json file to get presets for current examples pre loaded. 
* Select one of the presets. 

NOTE: Currently selecting Custom effects repeatedly will cause a crash / reboot. There must be a memory leak somewhere which has not been found yet...

To change or add effects:

* Select effect called ‘Custom effect’. The default effect will be executed
* Change a Custom effect: Go to the Segments tab. The name of the segment defines the filename of the effect to run. the program file (without .json) you want to run, if no name is given the default effect default(.json) will be used 

# Current status
* Only 1 segment
* No sliders
* Crash if selected again
* Run only simple programs. As this tool is developed step by step, more complex programs can be run later.

# How it works in detail

The program file contains commands which adhere to a standard. These commands are specified in a definition file. By this we can create and further develop our own WLED language.

To run this, a tool called Arduino Real Time Interpreter ([ARTI](https://github.com/ewoudwijma/ARTI)) is used. Actually this tool has been made to make Custom effects possible in WLED but can also be used without WLED. The tool is build using compiler technology and can support not only the WLED definition file but 'any' definition file. 

Another definition file can be created if you want to run commands in another coding language (inspired by [Yacc](https://nl.wikipedia.org/wiki/Yacc)). In the Arti repository pas.json is added as a demo to show an example of another definition file.

# More
* Sr vs ac
