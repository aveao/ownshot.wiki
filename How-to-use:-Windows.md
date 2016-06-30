### How can I use this?
First of all, create a FTP user in your server.

Then, download the v2.5.zip and extract it.

On the directory you extracted them to, there are four files called `serverlink.txt, ftpuser.txt, ftppass.txt and ftpdir.txt`, you need to edit them.

On `serverlink.txt` file, write the link it'll copy to the clipboard. Replace image name with `imagename`. Ex. `http://ardao.me/files/imagename`

On `ftpuser.txt` file, write the FTP username. Ex. `screenshotftpuser`.

On `ftppass.txt` file, write the FTP password. Ex. `correcthorsebatterystaple`.

On `ftpdir.txt` file, write the FTP link and directory. `%2F` returns you to / directory. Replace image name with `imagename`. Ex. `ftp://ardao.me/%2F/var/www/ardaome/public_html/files/imagename`

Run the `ownshot.exe` file.

If you want to run it at startup, open the startup folder (Run (`Win+R`): `shell:startup`) and copy a **shortcut** of the `ownshot.exe` file to the startup directory. Be sure to use a shortcut as ownshot keeps a copy of your screenshots at the running directory, if you fail to do it, you might be welcomed by hundreds of pictures at your next restart.


### How to take a screenshot?

`Ctrl` + `Shift` + `4`: Full Screen

`Ctrl` + `Shift` + `5`: Current Window

`Ctrl` + `Shift` + `6`: Partial