These are my syntax specific settings for working with GDL:

```json
{
	"color_scheme": "Packages/GDL/GDL-dark.tmTheme",
	"rulers": [80,120]
}
```

***

Sublime Text works file based, so every setting has to be written instead of having a GUI for this.  
It makes ST very powerful but also might scare of new users.  
  
To open the syntax specific preference file open a document where the syntax is set to GDL.  
Then go to `Preferences > Settings – More > Syntax Specific – User`. The file should be empty when opened the first time. In any case I recommend to copy atleast the first "rule" into the document. This will set the `color scheme` so GDL syntax will be highlighted right.  
Of course you can point to you own scheme here also. 
  
The second option will create vertical rulers behind 80 and 120 chars. This is only for a visual reminder not to create to long lines while coding.

***

If you want so sneek peek into my general ST user settings, you can do this [here](https://gist.github.com/runxel/4643bf799d92ce2f7739a71dd5394609).