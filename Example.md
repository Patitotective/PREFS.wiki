# Why use PREFS?

Imagine that you're creating a simple app that browse an audio file and convert it into the format you want. You would like to save the users preferences to make it more comfortable and do not have to ask it all the time.

### Install and import

On windows:
`pip install PREFS`

On MacOS and Linux:
`pip3 install PREFS`

Once you've installed it, you need to import it:

```Python
import PREFS
```

### Creating PREFS file:

To create a PREFS file you need to create an instance of the PREFS class (inside the PREFS library).

```Python
prefs = {"lang": "en", "theme": "light", "lastPath": ""}
UserPrefs = PREFS.PREFS(prefs)
```

PREFS class requires a dictionary with the default preferences, in this case we will have `language`, `theme`, and `lastPath` to store the last browsed path.

### Reading prefs:

When you are making your game or application you will need to get the user preferences.  
There are two ways:

-   Using `ReadPrefs()` that will return a dictionary reading the PREFS file.
-   Calling the `file` attribute from the UserPrefs instance, which will have the same result as using `ReadPrefs()`

Printing the prefs:

```Python
print(UserPrefs.ReadPrefs())

>>> {'lang': 'en', 'theme': 'light', 'lastPath': ''}
```

Because `ReadPrefs()` and `file` return a dictionary you can print a certain pref:

```Python
print(UserPrefs.file["theme"]) # Using file attribute

>>> light
```

### Writing prefs:

Also if the user wants to change the theme to dark or change the language you will need to write prefs.  
To do that you need `WritePrefs()` function, which requires two parameters:

-   pref (str): The pref to be modified if it exists or created if it doesn't.
-   value (any): The value of the pref.

For example:

```Python
print(UserPrefs.file)
>>>  {'lang': 'en', 'theme': 'light', 'lastPath': ''}

UserPrefs.WritePrefs("theme", "dark")

print(UserPrefs.file)
>>>  {'lang': 'en', 'theme': 'dark', 'lastPath': ''}

```

If pref doesn't exist it will be created:

```Python
print(UserPrefs.file)
>>>  {'lang': 'en', 'theme': 'dark', 'lastPath': ''}

UserPrefs.WritePrefs("lastFile", "audio.wav")

print(UserPrefs.file)
>>>  {'lang': 'en', 'theme': 'dark', 'lastPath': '', 'lastFile': 'audio.wav'}
```

You will have noticed that if you run the code again you will get:

```Python
>>> {'lang': 'en', 'theme': 'dark', 'lastPath': '', 'lastFile': 'audio.wav'}
```

That's because the file stays there after the program ends.

---

If you want to see the whole example check [Example file](https://github.com/Patitotective/PREFS/blob/main/PREFS/example.py)
For advanced information and to process huge data see [Advanced](https://github.com/Patitotective/PREFS/wiki/Advanced)
