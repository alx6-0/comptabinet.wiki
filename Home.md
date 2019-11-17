Welcome to the comptabinet wiki!
# Code organisation
## Main.py
Manages main window - mostly tkinter commands
Fires sqlite3 requests to the database (via lesDonnes.py) to fill and save tkinter labels
Includes a dynamic entry filter (column 0)

## LesDonnees.py
Manages sqlite3 database and pass-through requests from main interface

## fenetreSoins.py
Reason for consultation master data management :  
* main window displayed text
* printable text
* price

Creates a new window with master items list, editable labels with save / remove option
Yet changes are only applied to main window after app. restart

# To do / issues
## fenetreSoins.py
Creates a new window but does not update related main window dropdown selector -> i'd like to avoid double referencing (easy) solution