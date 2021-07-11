# PREFS DOCUMENTATION

## Why?

**PREFS's purpose is to facilitate the process of store and manage user preferences, simple but useful library.**

## Installation:

On windows:
`pip install PREFS`

On MacOS and Linux:
`pip3 install PREFS`

### Syntax:

PREFS library has inside a class called also PREFS, you have to create an instance of this class to create a new PREFS file:
PREFS class has one required parameter, which is a dictionary with the default preferences, default means the preferences that all users will have at first time.

```Python
UserPrefs = PREFS.PREFS(prefs = {"theme": "light", "lang": "en", "keybindings": {"Ctrl+C": "Copy", "Ctrl+V": "Paste", "Ctrl+X": "Cut"}})
```

This code will create a file like this:
```
#PREFS
theme=light
lang=en
keybindings=>
  Ctrl+C=Copy
  Ctrl+V=Paste
  Ctrl+X=Cut

```

The main methods to manage the preferences are are:

-   `ReadPrefs()`: Returns a dictionary reading the PREFS file.

-   `WritePrefs()`: Requires two arguments, first the name of the pref that you want to change (if pref exists) or create if it doesn't, and second argument is the value that you want to asign to the pref. If using nested dictionaries pass in key parameter the keys path separated by a forward slash, e.g.: WritePrefs("keybindings/Ctr+C", "Ctrl+D")

-   `ConvertToJson()`: Converts the PREFS file into a json one.

Methods outside PREFS class:

-   `ReadJsonFile()`: Requires a the filename of the json file to read and returns it's value.

-   `GetStats()`: Returns and prints the PREFS library stats using pypistats (https://pypi.org/project/pypistats/).

---

Click [Example](https://github.com/Patitotective/PREFS/wiki/Example) to see an example.
Click [Advanced](https://github.com/Patitotective/PREFS/wiki/Advanced) to see advanced information.
More info at [Extra](https://github.com/Patitotective/PREFS/wiki/More).
