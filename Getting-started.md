## Download ##
Stable releases can be found on the [Releases](https://github.com/DaveMDS/epymc/releases) page. If, instead, you are interested in the latest development version just clone the master branch.

## Install ##

Requirements:
- A recent version of EFL, Elementary and Python-efl ([download](http://enlightenment.org/p.php?p=download))
- python-mutagen for mp3 metadata extraction (only available for python2.X)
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

To run the media center simply run the `epymc` command from the console, or just use your applications menu: you should find `Emotion Media Center` under the `Audio Video` category.

More of the application options can be changed directly from the user interface.
All that options, and more, are stored in simple text file located at `<home>/.config/epymc/epymc.conf`, that you can easily edit with a text editor. A default file is created on start up.

For more detailed instructions on how to use the various modules look at the relative wiki pages.
