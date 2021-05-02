# Prerequests

Standard knowledge of Python. You know what the "command line" is (installation only).
This project is built on Windows  (win32x64). Please report any *nix (or Linux/Mac specific) specific bugs. 

# The kilt.get function

**Usage: `get(search="", mod_id=None, logging_level=config.global_level, modlist=config.modlist_default,
        index="relevance",
        offset=0,
        limit=10, saveDescriptionToFile=config.description_default, search_array=[],
        repeat=1, mod_versions=[], categories_meilisearch="", license_=None, mcversions=[], client_side=None,
        server_side=None)`**


If you simply run:
`from kilt import labrinth`
`labrinth.search("sodium")[0].name`
in the Python Shell, you should get "Sodium" as the result. 
It searches modrinh using labrinth then gets the 1st (0th) result, and gets it's name.

Search: The thing to search for. DEFAULT: ""        
mod_id (Incompatible with search): Directly get  the mod from its id. Faster. DEFAULT: None       
logging_level: The level of logging for Kilt. See [Runtime Config](../Runtime-Configuration) for details on the value.DEFAULT: logging.WARNING        
modlist: Where to save the list of mods (along with their authors and icons) in a HTML. When False, don't save it. DEFAULT: False     
index: How to search modrinth. Options are: {"newest", "updated", "downloads", "relevance"}. DEFAULT: "relevance" unless search is "", then its "newest"              
