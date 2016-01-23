#Using the Config Editor
The config editor is a small GUI application made to ease the editing of announcer pack mapping configuration files. The configuration files are stored in JSON format. They can be edited anyway you see fit, however the config editor is provided for convenience's sake.

![gui_image](Media/config_editor_gui.png)

The tree listing in the leftmost pane of the GUI shows all of the game cues. They have been categorized to make it easier to find specific sound cues. The leaf nodes (the nodes furthest into the tree which do not have children) are the actual sound cues. You may add file names to these cues and the files will be associated with them. A cue must be selected for you to associate files with it.

The edit box in the center of the GUI allows you to enter file names to be associated with the currently selected cue. You may enter file names in a one-per-line fashion and then click the `Add Name` button to create an association for all the files entered.

Another method of associating files is by dragging and dropping the physical file into the text box. This will read the file name and parse it. It will then enter the file into associations list for you in the most optimal format. Files are parsed with this regular expression--taking the `FileSubstring` group: 
```php
^(ann)?(ouncer)?_?(?<FileSubstring>.*).(vsnd_c|mp3)
```

The reason why files are parsed in such a way is because the associations are, sans extensions, compared to the files in the DotA soundpacks via an `endswith` function. This makes it possible to match files to cues across various announcer packs in which the packs have files with differing prefixes but matching file names.

#Contributing Config Files
Currently it is required that you fork the project and add your config files in and then send the project a pull request. In the future I may provide other facilities to ease contributions. At this point, however, the project is young enough for me to justify requiring PRs.