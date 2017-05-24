# Quick Start Guide
Just three steps to lunch Flat Fire...

## Installation
1. Upload files to your host and address to FF root (index.php). It redirects you to installation.
2. Set a root username and password. script needs FF root address too.
FF is ready to use...

NOTES:
- Script should have execute, read and write permission in "Database Directory" and normal mode for other files. Please care more about modes...
- FF has also more configurations like "Database Directory" (in "FFDB/Config.php") but you don't need change these settings in regular situations.
- Note that FF has demo content and demo paired clients, for more secure experience, burn them after reading!

## After installation
- You need only to include "FFDB/FlatFire.php" in your script...
- Flat Fire name space is "FFDB". You should care about this. for example, every time you want to call a function, it's necessary to call functions like this: "FFDB\functionX(input)"