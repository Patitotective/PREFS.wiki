# Why use PREFS?

Imagine that you're creating a simple app that loads an audio file and convert it into the format that you want. You would like to save the users preferences, such as theme, language or keybindings, to make it more user-friendly and comfortable to use, so do not have to ask it every time the user opens the program.

### Install and import

On windows:
`pip install PREFS`

On MacOS and Linux:
`pip3 install PREFS`

Once you've installed it, you need to import it into a new python file:

```Python
import PREFS
```

### Creating a PREFS file:

To create a PREFS file you need to create an instance of the PREFS class (inside the PREFS library).

```Python
prefs = {"lang": "en", "theme": "light", "keybindings": {"Ctrl+O": "loadAudio", "Ctrl+Q": "closeApp", "Ctrl+C": "convertFile"}, "lastPath": ""}

UserPrefs = PREFS.PREFS(prefs)
```

PREFS class requires a dictionary with the default preferences, in this case we will have `language`, `theme`, `keyBindings` and `lastPath` to store the last browsed path.
Also you can change the default filename ("prefs") to whatever you want, e.g.:
```Python
UserPrefs = PREFS.PREFS(prefs, filename="userPrefs")
```

### PREFS file.

When you open the `prefs.prefs` file you will see something like this:
```
#PREFS
lang=en
theme=light
keybindings=>
	Ctrl+O=loadAudio
	Ctrl+Q=closeApp
	Ctrl+C=convertFile
lastPath=

```  
A total human readable file that supports cascade/tree in nested dictionaries. 

### Reading PREFS:

When you are making your game or application you will need to get the user preferences to update the app or game settings.  

There are two ways:
-   Using `ReadPrefs()` that will return a dictionary reading the PREFS file.
-   Calling the `file` attribute from the UserPrefs instance, which have the same result as using `ReadPrefs()`

Printing the PREFS:

```Python
print(UserPrefs.ReadPrefs())

>>> {"lang": "en", "theme": "light", "keybindings": {"Ctrl+O": "loadAudio", "Ctrl+Q": "closeApp", "Ctrl+C": "convertFile"}, "lastPath": ""}
```

Because `ReadPrefs()` and `file` return a dictionary you can print a certain pref from it:

```Python
print(UserPrefs.file["theme"]) # Using file attribute

>>> light
```

### Writing PREFS:

Also if the user wants to change the theme to dark or change the language you will need to write PREFS.  
To do that you need to use `WritePrefs()` method, which requires two parameters:

-   `pref (str)`: The pref to be modified if it exists or created if it doesn't.
-   `value (any)`: The value of the pref.

For example:

```Python
print(UserPrefs.file)
>>>  {"lang": "en", "theme": "light", "keybindings": {"Ctrl+O": "loadAudio", "Ctrl+Q": "closeApp", "Ctrl+C": "convertFile"}, "lastPath": ""}

UserPrefs.WritePrefs("theme", "dark")

print(UserPrefs.file)
>>>  {"lang": "en", "theme": "dark", "keybindings": {"Ctrl+O": "loadAudio", "Ctrl+Q": "closeApp", "Ctrl+C": "convertFile"}, "lastPath": ""}

```

If pref doesn't exist it will be created:

```Python
print(UserPrefs.file)
>>>  {"lang": "en", "theme": "dark", "keybindings": {"Ctrl+O": "loadAudio", "Ctrl+Q": "closeApp", "Ctrl+C": "convertFile"}, "lastPath": ""}

UserPrefs.WritePrefs("lastFile", "audio.wav")

print(UserPrefs.file)
>>>  {"lang": "en", "theme": "dark", "keybindings": {"Ctrl+O": "loadAudio", "Ctrl+Q": "closeApp", "Ctrl+C": "convertFile"}, 
"lastPath": "", 'lastFile': 'audio.wav'}
```

What happens if you want to change the keyBindings? How do you access to nested dictionaries?
Well, in the pref parameter you need to pass the keys path separated by a forward slash, like this:
```Python
UserPrefs.WritePrefs("keybindings/Ctrl+Q", "Alt+F4")
```

You will have noticed that if you run the code again you will get:

```Python
>>> {"lang": "en", "theme": "dark", "keybindings": {"Ctrl+O": "loadAudio", "Alt+F4": "closeApp", "Ctrl+C": "convertFile"}, "lastPath": "", 'lastFile': 'audio.wav'}
```

That's because the file stays there after the program ends, that means that the preferences will be saved even if the program ends, and when the file is removed it will be created with the default PREFS.

---

If you want to see the whole example check [Example file](https://github.com/Patitotective/PREFS/blob/main/PREFS/example.py).

For advanced information see [Advanced](https://github.com/Patitotective/PREFS/wiki/Advanced)
More info at [Extra](https://github.com/Patitotective/PREFS/wiki/More).
