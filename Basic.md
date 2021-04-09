# Prerequests

Standard knowledge of Python. You know what the "command line" is (installation only).
This project is built on Windows  (win32x64). Please report any Unix (posix), or Linux/Mac specific bugs. 

# The kilt.search function

**Usage: `kilt.search(search="", mod_id=None, id_array=[], saveIcon=False, logging_level=logging.INFO, crash=False, modlist=None,
           filemode="w", openweb=False, output=True, outputfile=None, index="relevance",
           offset=0,
           limit=10, saveDescriptionToFile=None, web_save=None, download_folder=None, search_array=[],
           repeat=1)`**


If you simply run:
`import kilt`
`kilt.search("sodium").name`
in the Python Shell, you should get "Sodium" as the result. 
I'll explain this. 