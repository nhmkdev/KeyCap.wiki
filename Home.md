Welcome to the KeyCap wiki!

# V2 Refactor Planning/Design

* Add identifier to the file (to indicate version) -- Old format has none so a likely prefix should be a set of 0 value byes followed by an id and version
* Expand flag field size dramatically (32bits)
* New parameter 32bit field for each definition
* 8bit VKey field (remains as is, but use not overloaded)
* Direct key up and key down flags like with the mouse
* UI no longer has minimize button
* Exit UI only from systray icon