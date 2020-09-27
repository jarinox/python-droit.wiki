**DROIT IO WAS REMOVED WITH v1.1 - THIS WIKI PAGE REFERS TO A LEGACY VERSION OF DROIT**

python-droit offers an easy way to use different kind of input/output devices. The input/output (IO) is controlled using a `DroitIO` object stored inside of a `DroitResourcePackage`. Using this object several IO modules can be loaded. Standard input/output module is `console`. This functionality is currently only available if you don't install `python-droit` but just place your code in the root directory of the downloaded repository. If you installed `droit` using pip there will only be the `console` output module.

## Using DroitIO modules
For switching to another DroitIO module you just have to insert
```
rpack.io.activateModule("name-of-module")
```
after the definition of `rpack`.  
The functions `rpack.io.input()` and `rpack.io.output()` will now use this module.


# Creating DroitIO modules
A `DroitIO` module has to be placed inside the `droit/io` folder either as `module.py` or within a folder `module` which has an `__init__.py` file. The file has to contain at least those three functions:

- getinput()
- output()
- binaryQuestion()

Those functions are callable using `rpack.io` when the module is activated. The `getinput()` function is called `input()` when accessing using `rpack.io`. The `console.py` IO module looks like this:

```python
def output(text):
	print(text)

def binaryQuestion(question):
	answer = ""
	while(answer != "Y" and answer != "n"):
		answer = getinput(question + " [Y/n]: ")
	return (answer == "Y")

def getinput(question):
	inp = input(question)
	return inp
```