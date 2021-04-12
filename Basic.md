# Prerequests

Standard knowledge of Python. You know what the "command line" is (installation only).
This project is built on Windows  (win32x64). Please report any Unix (posix), or Linux/Mac specific bugs. 

# The kilt.search function

**Usage: `kilt.search(search="", mod_id=None, logging_level=config.global_level, modlist=config.modlist_enabled_by_default,
           index="relevance",
           offset=0,
           limit=10, saveDescriptionToFile=config.save_description_by_default, search_array=[],
           repeat=1)`**


If you simply run:
`from kilt import labrinth`
`labrinth.search("sodium")[0].name`
in the Python Shell, you should get "Sodium" as the result. 
It searches modrinh using labrinth then gets the 1st (0th) result, and gets it's name.