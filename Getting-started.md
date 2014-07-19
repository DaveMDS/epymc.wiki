## Install ##

Requirements:
- A recent version of the EFL plus elementary
- The python bindings for EFL
- The Emotion preferred engine atm is gstreamer1 or the generic/vlc
- python-mutagen, only available in py2 (for mp3 metadata extraction)
- python-bs4 for the Online Channels module

To install epymc on your system just run (as root):
```
python setup.py install
```

this will install in the default python directory for your distribution, you can change that by providing '--prefix=' param to the install command. 

To uninstall you can try (as root):
```
python setup.py uninstall
```
