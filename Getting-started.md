## Install ##

Requirements:
- A recent version of the EFL plus elementary
- The python bindings for EFL
- The Emotion preferred engine atm is gstreamer1 or the generic/vlc
- python-mutagen, only available in py2 (for mp3 metadata extraction)
- python-bs4 for the Online Channels module

To install epymc on your system just run:
```
python setup.py build
(sudo) python setup.py install
```

this will install in the default python directory for your distribution, you can change that by providing '--prefix=' param to the install command. 

To uninstall you can try (as root):
```
python setup.py uninstall
```

## Usage ##

To run the media center simply run the `epymc` command from the console, or just use your applications menu, you should find 'Emotion Media Center' under the 'AudioVideo' category.

More of the application options can be changed directly from the user interface.
All that options, and more, are stored in simple text file located at `<home>/.config/epymc/epymc.conf`, that you can easy edit with a text editor. A default file is created on start up.
