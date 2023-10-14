# How to use:


NOTE: Once a parse is performed, it is written to a local SQLite database. This means you do not HAVE to re parse everytime you open the app.
NOTE: The only value that is needed when entering a new character is the characters name. This must be spelled correctly.

Double click main.exe, inside of dist/main/main.exe. Go to File -> 'Set EQ Dir'. Enter the path to your main EQ folder, and click ok:

![](https://cdn.discordapp.com/attachments/1162507378340679751/1162762042596401215/image.png?ex=653d1d8a&is=652aa88a&hm=a79ff06e1184066de49aec61417d89745876144b64662c85756e8f985c72967c&)

The app works by parsing /output inventory files, log files, and output spellbook files. You MUST create the inventory and spellbook files in a specific format:

' /output inventory <charname> ' For example, '/output inventory Grixus'
![](https://cdn.discordapp.com/attachments/1162507378340679751/1162766622449217587/image.png?ex=653d21cd&is=652aaccd&hm=43610f6e37397cd181e31d4f9ce5eed772f77a2020a17367a44b13190fa64e31&)

This creates an inventory dump file named 'Grixus'. You must then add characters to your app by using File -> 'New Character'. You must spell the char name correctly. It must match the output inventory file, or else the inventory parse WILL NOT WORK.

The proper format for spellbook files is:

' /output spellbook <charname>spells ' For examples, '/output spellbook Grixusspells'

This creates a spellbook dump file that contains the spells that are memmed in the characters spellbook. You must type this out correctly in game or else the spellbook parser WILL NOT WORK.

Once you have typed in all your characters that you want to parse inventory and spellbooks from, and loaded into everquest and typed in the output commands, you can now parse the inventory / spellbooks. To do this, go to Inventory -> 'Parse All Inventory Files'. You can now access the Inventory Window through Inventory -> 'Open Inventory Reader', or by right clicking one of your characters and selecting 'Open Inventory'.

To update the location column on your characters, you can go to File -> 'Get All Camp Locations'. This works by parsing the LOG files for a character. Make sure regular logs are turned on, or this feature will do nothing.

To parse all of your log files for Yellow Texts, go to Yellow Text -> 'Create Yellow Text Database'. This parses the regular LOG files and creates a yellow text database. 

There is a Yellow Text Monitor feature that monitors the log folder, and detects which character you are playing, then starts to monitor the LOG file of that character. When a Yellow Text is detected in that characters LOG file, a screenshot is taken and a JPEG is created in the local folder 'killshots'. To toggle this process on, go to Yellow Text ->  Monitor Log Files for Yellow Text Screenshots. Then when you load into a character and start playing, it should pick up the correct LOG file. You will notice if it is working, because the console window will be printing all the lines it is parsing. This feature is slightly buggy, but mostly works. If you are having issues, just close the program and try again.

This program reads / writes to a local SQLite database, so you can enter your characters usernames and passwords if you wish to use the app for organization, although it is not needed. That feature is mostly for my own use, as I personally would never enter my passwords into someone elses everquest app.

