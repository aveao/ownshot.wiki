Note: This might work on OS X too, if it does, let me know by creating an issue on Github.

### How can I install this?

Install Mono. [See here for info about how to do it](http://www.mono-project.com/docs/getting-started/install/linux/).

First of all, create a FTP user in your server.

Then, download the latest binary and extract it.

On the directory you extracted them to, there are four files called `serverlink.txt, ftpuser.txt, ftppass.txt and ftpdir.txt`, you need to edit them.

On `serverlink.txt` file, write the link it'll show as notification (linux version can't copy to clipboard yet, sadly). Replace image name with `imagename`. Ex. `http://ardao.me/files/imagename` **(WARNING: UNLIKE WINDOWS VERSION, THIS VERSION INCLUDES A .PNG AT THE END OF FILE, DON'T INCLUDE .PNG ON THE LINK HERE)**

On `ftpuser.txt` file, write the FTP username. Ex. `screenshotftpuser`.

On `ftppass.txt` file, write the FTP password. Ex. `correcthorsebatterystaple`.

On `ftpdir.txt` file, write the FTP link and directory. `%2F` returns you to / directory. Replace image name with `imagename`. Ex. `ftp://ardao.me/%2F/var/www/ardaome/public_html/files/imagename` **(WARNING: UNLIKE WINDOWS VERSION, THIS VERSION INCLUDES A .PNG AT THE END OF FILE, DON'T INCLUDE .PNG ON THE LINK HERE)**

### How to take a screenshot?

Open the keyboard manager in your desktop manager, Ubuntu and Mint has one.

Create a custom shortcut and bind the executable files to whatever keys you want.

Here is how it looks for me: https://0ws.pw/e76a.png