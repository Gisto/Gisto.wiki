##Installing Gisto as portable in Windows.  

Gisto works like portable in windows.

For a non-installer version, you can download a zip file with last Windows Version from latest Gisto Nightly Builds, here: http://build.gistoapp.com/latest/ 
and extract it to some directory of your choosing.

If you want also saving app data in the directory Gisto is running from, follow these steps:  

1. Download and extract the last Windows Nightly Builds to one folder  
2. Create a empty file in that directory with the name **gisto.bat**  
3. Edit **gisto.bat** and write the following inside `gisto.exe --data-path="."`  
4. Start Gisto by double-clicking the gisto.bat file.  

Voilà!! You have your windows portable version of Gisto! :)
All data will be saved in this directory you are running Gisto from.