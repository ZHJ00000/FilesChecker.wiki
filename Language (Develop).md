The language pack of FilesChecker is based on Python modules, where each function corresponds to each displayed text.

Partial code of English language pack: 
```
import platform

FOR = ['FilesChecker', (4, 0)]
LANGUAGE = ['en_gb', ['English_United States'], 'English (Universal)']
AUTHOR = 'ZHJ'

def title():
    return 'FilesChecker'
def macoslocale():
    return 278  # wx.LANGUAGE_ENGLISH_US
def menuitem_startcheck():
    return 'Start Chec&k...'
def menuitem_startcheck_help():
    return 'Calculate the checksum and verify it. '
def menuitem_addfile():
    return 'Add &Files...'
def menuitem_addfile_help():
    return 'Add one or more files. '
def menuitem_addchecksum():
    return 'Add C&hecksum...'
def menuitem_addchecksum_help():
    return 'Add Checksum. '
def menuitem_additem():
    return '&Add Item...'
def menuitem_additem_help():
    return 'Add a item. '
```
`FOR[0]` is the software name, fixed as `FilesChecker`; `FOR[1]` is the version number; `FOR[2]`is the applicable operating system.
`LANGUAGE[0]` is the language ID defined by ZHJ; `LANGUAGE[1]` is the language code, which can be obtained in Python using `locale.getlocale()[0]`; `LANGUAGE[2]` is the friendly name of the language, which will be displayed in the software's language list. 

Reference file `./Languages/Lang-en_GB.py` to complete the translation. You can use the `platform` module to display different texts on different operating systems. 

Starting from v4.0, all language packs need to be signed by ZHJ. When you submit your language pack, ZHJ will check for obvious translation errors and confirm that it does not contain malicious code. Then ZHJ will sign your language pack and release it in the next version.

You can add `/DEBUG:DisableLangSign` in the startup parameters to disable language pack signing, but this parameter is not available in the official binary version.
