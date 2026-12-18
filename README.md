
**Newest Version : 2.2**


*old readme*

> cmdscript is one of the most useful scripting plugins in roblox, in
> its use it could be flexible : manageable, and fluent. With its use of
> the regular studio script editor, you are able to get more, including
> more advanced autocomplete, faster coding, less lag, and more comfort.
> Compatibility isn't an issue aswell, as this plugin is quiet, and
> optimized. There are also bulitin functions like run to run scripts,
> or req to require a module by its source, and mouse to get a
> MouseInstance. All of this as the cost of being free!

# [Latest Release](https://github.com/cashmoneyab/cmdscript/releases/latest) 
# What this really is.
This is **five years** in the making, **cmdscript** was made to rival with scripting plugins that execute code in and out of edit. The motivation? [***InCommand***](https://devforum.roblox.com/t/incommand-versatile-adaptable-command-execution/558996), which by far made me angry as I was pretty excited for it. boatbomber had introduced his new script box and I was so ready to just take the source code and skid it. However, it was not free and when I saw the video where they didn't have the entire set, I got angry and decided to make my own script box. That script box is now [**cos-ide**](https://github.com/cashmoneyab/cos-ide/tree/main) *(check that out later)*. 

But for the future of my own developing journey, I decided making tools would be a lot better than making games. 

***cmdscript is one of my greatest projects***, I argue greater with rojo or anything else. It's lightweight and packed full of features. It has had so many reworks to the point that I can barely remember how I had time for this. It really makes me sad that so many developers in this space feel the need to use generative AI to complete their projects.

*Inspired by command prompt, the command bar, all the cool shit you do in your CI/CD.
Inspired by the fake exploit executor plugins to fix anticheats.
Inspired by whatever inspired me to create the CTI program*

Thank you for using this plugin

# cmdscript has all of these features
**Catch Thread Injection (CTI) program** -> Catches threads/connections that are executed during edit to close them when needed to. 

**Saves @start to game** -> @start source code stays in each game it is ran in so you can get back to your code  *(temporary files do not stay and if they do they will not work anymore)*

 **Fast Action commands via '@' (the att symbol)** -> You can import and export .lua files, you can also use run to execute a cmdtab *(@start and temp tabs)*, you can use @select to paste selection into your code *(works with regular scripts too!)*
 
**Works in edit and in runtime (client and server)** -> You can use temporary tabs aswell

**run & require are custom functions that can run scripts or modules** -> require can use CTI to catch threads in module, not plural as it is not recursive.

**Shortcuts via bulit-in PluginAction shortcuts** -> not really PluginAction, its the PluginButton but it doesn't matter it works

**Built-in Console library** ->  based off of io library and the Console class ***(DOCS AT THE END)***

**Quiet, until it matters** ->  cmdscript directly connects to the console to report stuff that is happening, errors are catched and send as a warning or an error *(runtime does not warn errors)*.

**Open source and lightweight** -> All code is open source *(the way I code I really try to optimize everything and it's pretty hard to read turns out I have bad handwriting in both worlds)*
## Everything is authored by me, all code is typed out tested by me for years. 


Console library documentation
.**print** ( **string** ) instead of write we print to console which is confusing but then again this is based off of io and io does have write, but the console can't really support that sorry.
	
.**open** ( **string or {string}** ) -> {**content** = *file content encoded in text*, **name** = *file name*, **type** = *file type (no dot)*, **bytes** = *total # of bytes*} gives you a table of the files data (roblox does not support file paths)
	
.**clear** clears the console, its so simple compared to os.execute("cls")

.**IsOpen** *(bool)* tells if Console is open

.**ReadAll** -> *string* ReadLine basically, it gets input via a single line.

.**ReadKey** -> *character* Returns a character that the user inputs.

The rest of the values are cxui data for the easy interface.
*(cxui is a ui library like Roact and Rodux but better, don't kno if I should release lmk 👀)*




## Thank you for using cmdscript

*summary : cmdscript is a program oriented plugin for roblox, meant to execute code efficiently within runtime and edit, packed with features and created to be lightweight meant to be open-source.*
