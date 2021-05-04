# Create PREFS
Imagine that you're creating a tic tac toe, players don't want to type their names every time they play, also if your game has themes, you'd like to save user's favorite theme, for that i created PREFS.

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
```
Prefs = {"player1Name": "", "player2Name": "", "theme": "light"}
UserPrefs = PREFS.PREFS(prefs = Prefs)
```
In this simple example you have created your prefs, if you delete the file it will create with `Prefs` dictionary, that means that the prefs will be empty.

### Reading prefs:
If you want to print `UserPrefs` or get some pref value, you should use `ReadPrefs()` function, that returns a dictionary:

**Print all prefs:**
```
print(UserPrefs.ReadPrefs())
>> {'player1Name': '', 'player2Name': '', 'theme': 'light'}
```
**Print certain pref:**
```
print(UserPrefs.ReadPrefs()["player1Name"])
>>  
```

### Writing prefs:
Now you have to set a value to the prefs, for do that you have to use `WritePrefs()`. This function needs two arguments: the pref name and the value (if pref name doesn't exist it will be created):
```
UserPrefs.WritePrefs("player1Name", "Patitotective")

```
