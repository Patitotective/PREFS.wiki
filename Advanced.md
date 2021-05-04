## PREFS class paremeters
```
PREFS.PREFS(prefs, filename = "prefs", separator = "=", ender = "\n", interpret = False)
```
`prefs`: obligatory, a dictionary with the prefs that you want to store.

`filename`: optional, "prefs" as default, the name of the prefs file.

`separator`: optional, "=" as default, the character between the key and the value, don't change it for a character that is in the key.

`ender`: optional, line break as default, the character at the end of the value to separate different prefs.

`interprete`: optional, false as default, tells the program if you want to interpret the value as python.

# Tip for huge data process
Sometimes you have to process big data and you don't want to process it every time your runs the program, the solution is this:
```
Prefs = lambda: ProcessData()
UserPrefs = PREFS.PREFS(prefs = Prefs)
```
You only have to put lambda in your function.