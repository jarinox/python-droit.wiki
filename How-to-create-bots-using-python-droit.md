**THIS PAGE REFERS TO A LEGACY VERSION OF DROIT**  
There is a similar article using the latest version 1.1: [Introduction to Droit v1.1](https://github.com/jarinox/python-droit/wiki/Introduction-to-Droit-v1.1)  
  

Droit is a simple library for creating bots. It offers a method for not having to create an if-statement for each question the user may ask. Using python-droit you can instead easily define complex rules that create an output from the user-input. You will need to write a Droit Database for using python-droit. Please read [How to create Droit Databases](https://github.com/jarinox/python-droit/wiki/Droit-Databases) before you go on with this tutorial.

## Minimal bot
The most simple bot you can create is mostly equal to the `simpleIO()` function from python-droit. Don't use such a simple bot as it won't be able to work with complex databases and plugins.
```python
import droit

rawInput = input("Write something: ")
userinput = droit.models.DroitUserinput(rawInput)
rules = droit.loader.parseDroitXML("path/to/database.xml")
rpack = droit.models.DroitResourcePackage()
hits = droit.useRules(rules, userinput, rpack)
if(hits != []):
    variables = droit.tools.createVariables(inpVars=hits[0].variables, userinput=userinput)
    output = droit.formatOut(hits[0].rule.output, variables, rpack)
    print(output)
else:
    print("I don't know what to answer")
```
**How does it work?**  
At first the user-input given as a string using the parameter `rawInput` is converted to a DroitUserinput object. After that a Droit Database is loaded into the variable `rules`. The function `useRules()` will now check which rules fit to the user-input and return a list of `DroitSearchHit` objects sorted by relevance. If this list is empty the bot will tell you. Otherwise the first rule will be selected. It's first sub-index contains a list of variables read in by the input sub-rules. They are used to create variables for the `formatOut()` function. Finally the `formatOut()` function runs the output sub-rules and creates an output string.  

However this is not the recommended way of creating a bot. python-droit comes with a lot of features to make bots faster and more extendable.  

## A simple bot
Now we will have a look at a simple script that covers most features of python-droit. The following script can be found at [sample-bot.py](https://github.com/jarinox/python-droit/blob/master/sample/sample-bot.py).  

```python
# sample-bot.py - a sample bot using python-droit

import droit

rules = droit.loader.parseDroitXML("sample/german-sample.xml") # Load database

settings = droit.models.DroitSettings() # Get settings from config.json
plugins = droit.tools.loadPlugins() # Load plugins

rpack = droit.models.DroitResourcePackage(settings=settings, plugins=plugins) # Create object containig plugins and settings


running = True

while(running):
    try:
        rawInput = rpack.io.input("Droit> ") # Get input from the currently active input/output module
        userinput = droit.models.DroitUserinput(rawInput) # Create DroitUserinput object

        hits, rpack = droit.useRules(rules, userinput, rpack, rback=True) # Run userinput on database

        if(len(hits) > 0):
            hit = hits[0] # Select the first (best fitting) rule
            variables = droit.tools.createVariables(inpVars=hit.variables, userinput=userinput) #  Create a dict containig variables

            output, rpack = droit.formatOut(hit.rule.output, variables, rpack, rback=True) #  Generate the output from using an output-rule

            rpack.io.output(output) # Output the output-text using the currently active input/output module
        else:
            rpack.io.output("Can't find an answer on this question.")
    except KeyboardInterrupt:
        running = False
```

This bot uses a so called `DroitResourcePackage` to pass a settings object as well a preloaded plugins to each function. This enables some more functionality and increases the speed in many scenarios.  

For any output this script doesn't use python's `print()` function but `rpack.io.output()` which is equal to `print()` in the standard configuration. The `rpack.io.output()` function however can be easily extended to use text-to-speech instead of a simple output to console.