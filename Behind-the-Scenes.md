*Disclaimer: This was initially written by Remi Marchand on Dec 15, 2016. This is his understanding of AXIOME2 and may not reflect how AXIOME2 actually works. So without further ado, on with the show!*

## What happens when you call axiome from the command line
- axiome runs out of this directory: /usr/local/bin/, which allows it to be executed from anywhere on the server
- /usr/local/bin/axiome is a wrapper in python that runs axiome the same way as calling it based on its absolute path
- From there, the function main() in /axiome/axiome.py is called, which contains a command line parser

## How the ui subcommand works
To Be Completed

## How the process subcommand works
*This subcommand runs largely out out of the /axiome/modules.py file*
- The functions for analysis are defined in the class AxiomeAnalysis: It is described as a "Class that controls loading and activating of modules, creation of resulting Makefile and report"
- For the process subcommand to work, axiome must have an input .ax file. This would have been made from a previous step (probably axiome ui). The AxiomeAnalysis class initializer accepts a .ax file and parses it using an xml parser
- Everything is run through the \_\_init\_\_, so it is the only function that is called externally
- A key part of \_\_init\_\_ is that it loads the specified workflow. It does this by iterating through each element in the .ax file and appending it to a workflow list.
- Then, it loads all of the modules into AxModule objects, which in turn contain AxSubmodule objects. All of the objects are loaded from /axiome/res/modules
- It seems to load all of the submodules but only activate the subset that were specified. These become new activated_submodule objects
- \_\_init\_\_ writes the report using an AxReport object to initialize constants for the report, and writeHTML to actually write the data

## How the utility subcommand works
To Be Completed

*Fun fact: axiome currently resides in this directory: /usr/local/lib/python2.7/dist-packages/axiome-2.0.4-py2.7.egg/axiome/__init__.py*