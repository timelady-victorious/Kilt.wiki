An instance of the `Mod` class is called a `Mod object`

Syntax: `{url} : {key}` means the value at the URL (a JSON) with the key. {querry} means the querry sent to modrinth,as described in the Querry section.


# Attributes

It has the following attributes:  
1.`self.id`: the id of the mod, as returned by `api.modrinth.com/mod?{querry}, index 0: mod_id (minus the "local-")`  
Or by mod_id in the labrinth.search(mod_id={}) method.  
2.`self.downloads`: the number of downloads the mod, as as returned by `api.modrinth.com/mod/{self.id} : downloads`  
3.`self.discord`: the discord link of the mod, as returned by `api.modrinth.com/mod/{self.id} : discord_url`  
4.`self.name`: the name of the mod, as returned by `api.modrinth.com/mod/{self.id} : title`
5.`self.home`: the homepage of the mod, equal to `https://modrinth.com/{slug}` where {slug} is returned by `api.modrinth.com/mod/{self.id} : slug`  
5.`self.source`: the source (usually github page) of the mod, as returned by `api.modrinth.com/mod/{self.id} : source_url`  
6.`self.issues`: the place to suggest features and report bugs, usually located at `{self.source}/issues`, but is directorly returned by `api.modrinth.com/mod/{self.id} : issues_url`  
7. `self.date_published`: the date the mod was initialy added to modrinth, as returned by `api.modrinth.com/mod/{self.id} : published`  
8. `self.last_updated`: the date the mod was last updated, as returned by `api.modrinth.com/mod/{self.id} : updated`  
9. `self.license`: a JSON formatted like so:  
     `{"id":[the id of the license, e.g. lgpl-3],`   
      `"name": [the name of the license, e.g. GNU Lesser General Public License v3],`      
       `"url": [the url that defines the license, e.g. https://cdn.modrinth.com/licenses/lgpl-3.txt]}`   
This is returned by `api.modrinth.com/mod/{self.id} : license`   
10.`self.client_req` and `self.server_req`: checks to see if the mod is required on the client/server, if so returns True. Otherwise False.   
11. `self.client_opt` and `self.server_opt`: same but for optional   
12 `self.plugin`: only needed on servers  
13. `self.client_only`: only needed for clients   
14. `self.content_mod`: if needed on client and server.
15. `self.downloaded`: if the mod has been downloaded. Is `False` untill `{mod_object}.download()` is called.
16. `self.followers`: the number of followers the mod has, as returned by `api.modrinth.com/mod/{self.id} : followers`  
17. `self.categories` : the list of categories for the mod  
18. `self.body` : the description found on the mod's webpage  
19. `self.desc` (ALIAS: `self.description`) : the short description under the mod's name you see while searching modrinth.com/mods


# Methods
1. `{Mod object}.download(specific_version=None)`: attempts to download the latest version of the mod, or a specified version. Raises `error.NoVersionFound` if no version is found, and `error.SpecificVersionNotFound` if the version specified at `specific_version` is not found. These both inherent from error.VersionNotFound.    

2. `{Mod object}.save_icon(path=None)`: (path is set to cache/{mod name}.png by default.) Saves the icon of the mid to the specified location.

3. `{mod object}`.web_open(siteType="home", index_of_donation)`: opens the web page of the mod, either `home`, `issues`, `source`, `discord`, or `donantions`. Donations makes use of the `index_of_donations` arg. Simply doesn't open the web page if the URL is invalid (None, or the 1st index of an empty list).