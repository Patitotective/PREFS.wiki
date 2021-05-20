## PREFS class paremeters
```
PREFS.PREFS(prefs, filename = "prefs", separator = "=", ender = "\n", interpret = False, dictionary = False)
```
`prefs`: obligatory, a dictionary with the prefs that you want to store.

`filename`: optional, "prefs" as default, the name of the prefs file.

`separator`: optional, "=" as default, the character between the key and the value, don't change it for a character that is in the key name.

`ender`: optional, line break as default, the character at the end of the value to separate different prefs.

`interprete`: optional, false as default, tells the program if you want to interpret the value as python syntaxis (maybe if you store a dictionary that you want to interprete).

`dictionary`: optional, false as default, what it does is save the prefs as a dictionary avoiding any error at `ReadingPrefs()`.

# More functions
If you want to make a reset button for your prefs or you want to delete all information stored `ReWritePrefs()` is for you.
Optional you could pass a dictionary (prefs) with which you want to replace the previous, or don't pass any parameter and reset the prefs (with the prefs when initializing). 
```
import PREFS

Prefs = {"player1Name": "", "player2Name": "", "theme": "light"} #Initial preferences
UserPrefs = PREFS.PREFS(prefs = Prefs) #Initializing PREFS class

UserPrefs.WritePrefs("player1Name", "Patitotective") #Changing player1Name to "Patitotective"
UserPrefs.WritePrefs("theme", "dark") #Changing "light" theme to "dark"

print(UserPrefs.ReadPrefs()) #Printing prefs
>> {'player1Name': 'Patitotective', 'player2Name': '', 'theme': 'dark'}

UserPrefs.ReWrite() #Reseting prefs with initial prefs

print(UserPrefs.ReadPrefs()) #Printing prefs after reseting
>> {'player1Name': '', 'player2Name': '', 'theme': 'light'}
```

# Tip for huge data process
Sometimes you have to process big data and you don't want to process it every time your runs the program, the solution is this:
```
import PREFS
def ProccesData():
    #Your code that returns the data that you want to store

Prefs = lambda: ProcessData() #ProcessData() is the function that returns data to be stored in file.
UserPrefs = PREFS.PREFS(prefs = Prefs)
```
You only have to put lambda in your function, and this function only will called when the file be deleted or you reset it.