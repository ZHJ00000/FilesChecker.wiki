The language pack of FilesChecker is based on Python modules, where each function corresponds to each displayed text.

Partial code of English language pack: 
```
# coding=utf-8
# Copyright ©2025 ZHJ.

FOR = ['FilesChecker', (3, 1, 3), 'Windows']
LANGUAGE = [['English_United States'], 'English (Generic)', 'en_gb']
def s1():
    return 'FilesChecker'
def s2():
    return 'Start Chec&k'
def s3():
    return 'Add &File...'
def s4():
    return 'Add C&hecksum...'
def s5():
    return '&Open Task List...'
def s6():
    return '&Save Task List...'
def s7():
    return '&Export Check Result...'
def s8():
    return '&Clear List'
def s9():
    return '&Setting...'
def s10():
    return 'E&xit'
```
`FOR[0]` is the software name, fixed as `FilesChecker`; `FOR[1]` is the version number; `FOR[2]`is the applicable operating system.
`LANGUAGE[0]` is the language code, which can be obtained in Python using `locale.getlocale()[0]`; `LANGUAGE[1]` is the friendly name of the language, which will be displayed in the software's language list; `LANGUAGE[2]` is the language ID defined by ZHJ.

Reference file `language_English.py` to complete the translation.
