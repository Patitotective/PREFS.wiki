## PREFS class paremeters

```Python
PREFS.PREFS(prefs: dict, filename: str="prefs", extension: str="prefs", separator: str="=", ender: str="\n", 
        interpret: bool=False, dictionary: bool=False, verbose: bool=False, cascade: bool=True)
```

```Python
prefs (dict): A dictionary with the default preferences.
filename (str, optional="prefs"): The name of the file (can include path).
extension (str, optinal="txt"): The extension of the file.
separator (str, optional="="): The character between pref and value in the file.
ender (str, optional="\n"): The character at the end of each pref:value.
interpret (bool, optional=False): Interpret the value stored as python.
dictionary (bool, optional=False): Writes the prefs as a python dictionary (avoid any error at reading).
verbose (bool, optional=False): Print messages of all operations.
cascade (bool, optional=True): If dictionary inside dictiory indent second dictionary.
```

## PREFS class methods

```Python
def CheckFile(self):
    """
        Try to call ReadPrefs() method and if raises FileNotFoundError calls CreatePrefs() method.

        Returns:
            None
    """

def ReadPrefs(self) -> str:
    """Reads prefs file and returns it's value in a dictionary.

        Returns:
            A dictionary with all the prefs.
    """

# The below code is from https://stackoverflow.com/questions/17858404/creating-a-tree-deeply-nested-dict-from-an-indented-text-file-in-python/24966533#24966533
def GetLinesProperties(self, lines: list) -> dict:
    """Given the list of lines of the prefs file returns a dictionary with 
        each line's properties, such as key, val and indentLevel.
    
        Note:
            This code is based on this answer https://stackoverflow.com/questions/17858404/creating-a-tree-deeply-nested-dict-from-an-indented-text-file-in-python/24966533#24966533.

        Args:
            lines (list): The list of the prefs file lines.

        Returns:
            A list of dictionaries, each dictionary contains the line's properties, such as key (pref). the pref's value and the indentLevel (representing nested dictionaries).
    """

def TreeToDict(self, ttree: dict, level: int=0) -> dict:
    """Given the result of GetLinesProperties() returns a dictionary with the prefs.

        Note:
            This code is based on this answer https://stackoverflow.com/questions/17858404/creating-a-tree-deeply-nested-dict-from-an-indented-text-file-in-python/24966533#24966533.

        Args:
            ttree (dict): List of dictionaries with lines properties, such as key, val and indentLevel.

        Returns:
            A dictionary interpreting ttree.
    """

def DictInsertOrAppend(self, adict: dict, key: str, val: any):
    """Insert a value in dict at key if one does not exist
        Otherwise, convert value to list and append
    
        Note:
            This code is based on this answer https://stackoverflow.com/questions/17858404/creating-a-tree-deeply-nested-dict-from-an-indented-text-file-in-python/24966533#24966533.
        
        Args:
            adict (dict): A dictionary to insert or append info.
            key (str): The key to insert of append.
            val (any): The values to insert of append to the key.
    """
# The above code is from https://stackoverflow.com/questions/17858404/creating-a-tree-deeply-nested-dict-from-an-indented-text-file-in-python/24966533#24966533

def CreatePrefs(self, prefs: dict) -> None:
    """Creates a file with the prefs that you pass.

        Args:
            prefs (dict): The prefs that will write in the file.

        Returns:
            None
    """

def DictToText(self, prefs: dict, indent: str="") -> str:
    """Converts the prefs dictionary to prefs file.

        Args:
            prefs (dict): a dictionary with the prefs to convert to text.
            indent (str=""): How much indent the text

        Returns:
            An string with the prefs, ready to write.
    """ 

def EvalDict(self, prefs: dict) -> dict:
    """Evaluate dict with strings representing python types (using EvalString() method).

        Args:
            prefs (dict): A dictionary to evalueta and iterate through.

        Returns:
            The same dictionary with all values intrepreted.
    """

def EvalString(self, string: str) -> any:
    """Evaluates representation of python types, str, bool, list.
        
        Args:
            string (str): A string to evaluate.

        Returns:
            The string evalueated.
    """

def WritePrefs(self, pref: str, value: any) -> None:
    """Change the pref that you pass with the value that you pass, if doesn't exist, new pref.
        To change nested dictionary pass path, e.g.: WritePrefs(pref="keybindings/Copy", value="ctrl+c")
        
        Args:
            pref (str): the name of the pref that you want to change, if it doesn't exist, it will create it.
            value (any): the value that you want to assign to the pref.

        Returns:
            None

    """

def ChangeNestedDictionaryVal(self, myDict: dict, keys: str, val: any) -> dict:
    """Iterate through given dictionary until find last key and set that key to the given value.

        Args:
            myDict (dict): A dictionary to search to/change value.
            keys (str): A "path" to the key. e.g.: "keybindings/Copy".
            val (any): The val to set to the key.

        Returns:
            The given dictionary changing the given key to the given value.
    """

def OverWritePrefs(self, prefs: dict = None) -> None:
    """Over writes the current prefs with the default prefs, if dictionary passed over write the prefs with these.
        
        Args:
            prefs (dict, optional): New prefs, if empty reset prefs to default ones.

        Returns:
            None  
    """
        
def ChangeFilename(self, filename: str) -> None:
    """Changes the name of the file.
    
    Note:
        The filename will be changed but you have to change it's name at class init, other wise a PREFS file with the old name will be created when you run the program again.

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

More info at [Extra](https://github.com/Patitotective/PREFS/wiki/More).
