### How can I use this?
First of all, create a FTP user in your server.

Then, download the v3.zip and extract it.

On the directory you extracted them to, there is a file called `ownshot.ini`, you need to edit it. Here are the values you'll need to input:

UploadMethod = FTP or "something.exe", the file name will be given to something.exe and it's only STDOUT (Console.Write) will be considered the link.

FTPDirectory = Write the FTP link and directory. `%2F` returns you to / directory. Replace image name with `imagename`. Ex. `ftp://ardao.me/%2F/var/www/ardaome/public_html/files/imagename`

ServerLink = Write the link it'll copy to the clipboard. Replace image name with `imagename`. Ex. `http://ardao.me/files/imagename`

FTPUser = write the FTP username. Ex. `screenshotftpuser`.

FTPPassword = write the FTP password. Ex. `correcthorsebatterystaple`.

DeleteMode = Should ownshot remove the images after uploading them? Remove the line or enter anything other than Yes if it shouldn't.

Run the `ownshot.exe` file.

If you want to run it at startup, open the startup folder (Run (`Win+R`): `shell:startup`) and copy a **shortcut** of the `ownshot.exe` file to the startup directory. Be sure to use a shortcut as ownshot keeps a copy of your screenshots at the running directory (unless you have deletemode enabled, but still, it has ico, config etc etc), if you fail to do it, you might be welcomed by hundreds of pictures at your next restart.


### How to take a screenshot?

`Ctrl` + `Shift` + `4`: Full Screen

`Ctrl` + `Shift` + `5`: Current Window

`Ctrl` + `Shift` + `6`: Partial