# Create PREFS
Imagine that you're creating a tic tac toe, players don't want to type their names every time they play, so you need prefs, also if your game has themes, you'd like to save user's favorite theme, for that i created PREFS.

### Install and import
On windows:
```pip install PREFS```

On Mac and Linux:
```pip3 install PREFS```

Once you've installed then import:
```
import PREFS
```

### Initializing class:
PREFS class requires a dictionary with the prefs to store.
```
Prefs = {"player1Name": "", "player2Name": "", "theme": "light"}
UserPrefs = PREFS.PREFS(prefs = Prefs)
```
In this simple example you have created your prefs, if you delete the file it will create with `Prefs` dictionary, that means that the prefs will be reseted always you delete the file.

### Reading prefs:
If you want to print `UserPrefs` or get some pref value, you should use `ReadPrefs()` function, that returns a dictionary:

**Print all prefs:**
```
print(UserPrefs.ReadPrefs())

>> {'player1Name': '', 'player2Name': '', 'theme': 'light'}
```
**Print certain pref:**
```
print(UserPrefs.ReadPrefs()["theme"])

>> light
```

### Writing prefs:
Also you can set prefs values, for do that you have to use `WritePrefs()`. This function needs two arguments: the pref name and the value:
```
print(UserPrefs.ReadPrefs())

UserPrefs.WritePrefs("player1Name", "Patitotective")

print(UserPrefs.ReadPrefs())

>>  {'player1Name': '', 'player2Name': '', 'theme': 'light'}
>>  {'player1Name': 'Patitotective', 'player2Name': '', 'theme': 'light'}

```
If pref doesn't exist it will be created:
```
print(UserPrefs.ReadPrefs())

UserPrefs.WritePrefs("player3Name", "Remonks")

print(UserPrefs.ReadPrefs())

>>  {'player1Name': 'Patitotective', 'player2Name': '', 'theme': 'light'}
>>  {'player1Name': 'Patitotective', 'player2Name': '', 'theme': 'light', 'player3Name': 'Remonks'}
```

For advanced information and to process huge data see [Advanced](https://github.com/Patitotective/PREFS/wiki/Advanced)