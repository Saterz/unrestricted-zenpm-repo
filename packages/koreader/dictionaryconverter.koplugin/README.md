# Summary
This project tries to fix a problem which I've had mutiple times, I didn't remember a character or a place while reading a book. 

Right now, I use the Koreader framework (link) to read in my kindle, and I thought, "wouldn't it be cool to have a character dictionary?". 

Well, Koreader allows dictionaries in StarDict format and there are some apps to make your own, but as they did not suit my needs, I made my own.

The script is made in python and it reads a txt file to generare the dictionary. 

As it is, it can work, but you need to update the source file and run the script in a computer. But we can take it a step further. 

Koreader allow the creations of plugins in Lua and has a built-in text editor. With this you can edit the source file while reading when you find new information about something, and run the plugin to update the dictionary. 

Right now the transformation of the script from python to lua is in finished, and now the goal is to make a plugin.


# How to add and use plugin
