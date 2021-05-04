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
PREFS = PREFS.PREFS(prefs = prefs)
```
In this simple example you have created your prefs, if you delete the file it will create with `Prefs` dictionary, that means that the prefs will be empty.

### Writing prefs:
