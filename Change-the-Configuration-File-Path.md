In some cases, PinStack may fail to read or write the configuration file correctly, causing settings to have no effect. Manually changing the configuration file path can solve this problem.

### Steps

1. Exit PinStack.
2. Locate and open the **Documents** folder.
   - Copy and paste `%USERPROFILE%/Documents` into the File Explorer's address bar to quickly access the folder.
3. Create a new folder named `PinStack`, then create an empty text file inside this folder.
   - For the **Microsoft Store version**, rename the file to `uwp.ini`.
4. Reopen the program. From now on, PinStack will use this file for reading and writing configuration settings.

### Additional Tip

Similarly, creating a `user.ini` file in the `%USERPROFILE%/Documents/PinStack` folder can also change the user configuration file path used by PinStack.
