# ImVert - Image Bulk Re-Formatter, Re-Sizer, Re-Namer

## What is it?

ImVert is a simple windows application that allows you to perform bulk editing on a set of images. 

![ScreenShot](https://github.com/russellnbrown/imvert/blob/master/imvert/screenshots/imvert_screen.png)

Images can be:-

* ReSized - Specify the max length of an axis any any image exceeding this will be shrunk to fit whilst still maintaining aspect ratio
* ReFormatted - Specify the output format for an image. Any image not already in this format will be converted to the new format
* ReNamed - You can specify a prefix for use in renaming images. Images will be re-named with this prefix and a simple sequence number.

## How to use?

Select the folder containing your files using  the 'Select Folder' button in the 'File Selection' section. 
Optionally select 'Include Sub Folders' to process and sub-folders and 'Backup' to keep a backup copy of any file which would be changed ( saved in the imvertbackup folder ).

In the 'Conversion' section, select the operations you wan to perform.

Then click the 'Process' button.

## What is it written in?

It has been written in C# using WPF and NetCore 3.1 

# Where can I get it ?

You can either download & compile from <a href="https://github.com/russellnbrown/imvert">source</a> or just use the precompiled <a href="https://github.com/russellnbrown/imvert/blob/master/imvert/binaries/imvert.zip">binary</a>





