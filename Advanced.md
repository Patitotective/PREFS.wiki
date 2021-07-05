## PREFS class paremeters

```
PREFS.PREFS(prefs: dict, filename: str="prefs", extension: str="txt", separator: str="=", ender: str="\n", interpret: bool=False, dictionary: bool=False, debug: bool=False)
```

```Python
prefs (dict): A dictionary with the default preferences.
filename (str, optional="prefs"): The name of the file (can include path).
extension (str, optinal="txt"): The extension of the file.
separator (str, optional="="): The character between pref and value in the file.
ender (str, optional="\n"): The character at the end of each pref:value.
interpret (bool, optional=False): Interpret the value stored as python.
dictionary (bool, optional=False): Writes the prefs as a python dictionary (avoid any error at reading).
debug (bool, optional=False): Print messages of all operations.
```

## PREFS class methods

```Python
def ReadPrefs(self) -> str:
    """
        Try to read the prefs and if the file doesn't exist call the CreatePrefs() function to create it.

        Returns:
            A dictionary with all the prefs.
    """

def CreatePrefs(self, prefs: dict) -> None:
    """
        Creates a file with the prefs that you pass.

        Args:
            prefs (dict): The prefs that will write in the file.

        Returns:
            None
    """

def WritePrefs(self, pref: str, value: any) -> None:
    """
        Change the pref that you pass with the value that you pass, if doesn't exist, new pref.

        Args:
            pref (str): the name of the pref that you want to change, if it doesn't exist, it will create it.
            value (any): the value that you want to assign to the pref.

        Returns:
            None

    """

def OverWritePrefs(self, prefs: dict = None) -> None:
    """
        Changes the prefs with the prefs that you pass or if you don't pass nothing reset the current prefs (with the values at initializing).

        Args:
            prefs (dict, optional): New prefs, if empty reset prefs.

        Returns:
            None
    """

def ChangeFilename(self, filename: str) -> None:
    """Changes the name of the file.

    Note:
        The filename will be changed but you have to change it's name at class init.

    Args:
        filename (str): the new name of the file.

    Returns:
        None

        """

def DeleteFile(self) -> None:
    """Deletes the prefs file (if you run your code again it will be created again).

    Returns:
        None

    """

def ConvertToJson(self, filename: str="", extension: str="json") -> None:
    """Converts the prefs file to a json file.

    Args:
        filename (str, optional=""): As default the same name as your prefs file but with .json extension.
        extension (str, option="json"): json file extension.

    Returns:
        None
    """

```

## Indepent methods

```Python
def ReadJsonFile(filename: str, extension: str="json"):
    """Reads Json files and returns it's value.

    Note:
        Object (dict) expected.

    Args:
        filename (str): The name of the json file to read
        extension (str, optional="json"): The extension of the json file.

    Returns:
        dict
    """

def GetStats(mode: str="overall", period: str="", mirrors: bool=None, version: str="", os: str="", format: str="markdown"):
    """Shows you the stats of the PREFS library using pypistats (https://pypi.org/project/pypistats/).

    Args:
        mode (str, optional="overall"): [recent, overall, python_major, python_minor, system]
        period (str, optional): [day, week, month]
        format (str, optional): [json, markdown, rst, html]
        mirrors (bool, optional): Show overall stats with mirrors.
        version (str): Python version to show stats.

    Returns:
        str: pypistats string with prefs stats
    """

```

You can `export/import` json files using `ConverToJson()` and `ReadJsonFile()` respectly.
Extra info at [Extra](https://github.com/Patitotective/PREFS/wiki/More)
