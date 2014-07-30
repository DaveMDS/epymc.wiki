**EpyMC** use the standard **gettext** way for handling translations, all you need to do to provide a new language is to edit it's .po file.

### Add a new language ###
To add a new language to **EpyMC** just add it's code (ex: "it" or "en") to the `LINGUAS` file present in the `data/locale` folder of the sources and run:
```
python setup.py build_i18n
```
to generate the new empty po file under `data/locale/your_code.po`

### Editing of po files ###
Once you generate the empty po file you can edit it with a text editor or (much better) use the [poedit](http://poedit.net/) application to edit the file. If you are editing a new po file don't forget to fill the information in the header of the file (just look at other existing file), really important are the `charset` (usually `UTF-8`) and the `Plural-Forms`.