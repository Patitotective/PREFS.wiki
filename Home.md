# PREFS DOCUMENTATION

## Why?

**PREFS's purpose is to facilitate the process of store and manage user preferences, simple but useful library.**

## Installation:

On windows:
`pip install PREFS`

On MacOS and Linux:
`pip3 install PREFS`

### Syntax:

PREFS library has inside a class also called PREFS, you have to create an instance of this class to call all functions. Each new instance is a new prefs file:
This class has one required parameter, which is a dictionary with the default preferences, default means the preferences that all users will have at first time.

```Python
UserPrefs = PREFS.PREFS(prefs = {"theme": "light", "lang": "en"})
```

The main methods are:

-   `ReadPrefs()`: Returns a dictionary with your prefs.

-   `WritePrefs()`: Requires two arguments, first the name of the pref that you want to change (if pref exists) or create if it doesn't, and second argument is the value that you want to asign to the pref.

-   `ConvertToJson()`: Converts the prefs file to a json one (with the same filename)

Methods outside PREFS class:

-   `ReadJsonFile()`: Requires the filename to read the json file.
-   `GetStats()`: Returns and prints the PREFS library stats using pypistats (https://pypi.org/project/pypistats/).

---

Click [Example](https://github.com/Patitotective/PREFS/wiki/Example) to see an example.
