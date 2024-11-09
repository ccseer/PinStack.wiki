### How to Edit:

1. Exit the PinStack application.
2. Open File Explorer and enter `%localappdata%/Corey/PinStack` in the address bar. You will find a file named `user.ini` in this folder (if it’s not found, use Everything or the system search feature to locate it).
3. Open `user.ini` and find the field you want to modify. Change the value after the equal sign and save the file.
   - To reset a specific field, simply delete that line. The default value will be applied the next time you start the program.
   - To reset the entire file, delete `user.ini`. A new file with default settings will be generated upon the next startup.
4. Restart PinStack for the changes to take effect.

### Field Descriptions

- `shortcut_*`: Keyboard shortcuts that cannot be modified within the application.
- `preview_by_hover`: `true/false`, determines whether the preview is switched by hovering the mouse.
- `list_item_height_variant_*`: The maximum height for each item when the list item height is set to "variant".
- `list_item_max_count*`: The maximum number of entries the program will save.
- `img_saving_path`: The default path for saving images. If the custom path does not exist, the default download folder will be used.
