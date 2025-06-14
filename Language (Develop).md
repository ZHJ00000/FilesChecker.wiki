The language pack of FilesChecker is based on Python modules, where each function corresponds to each displayed text.

Partial code of English language pack: 
```
# coding=utf-8
# Copyright ©2025 ZHJ. All Rights Reserved.

FOR = ['FilesChecker', (3, 1), 'Windows']
LANGUAGE = [['English_United States'], 'English (Generic)']
def s1():
    return 'FilesChecker'
def s2():
    return 'Start Chec&k'
def s3():
    return 'Add &File…'
def s4():
    return 'Add C&hecksum…'
def s5():
    return '&Open Task List…'
def s6():
    return '&Save Task List…'
def s7():
    return '&Export Check Result…'
def s8():
    return '&Clear List'
def s9():
    return '&Setting…'
def s10():
    return 'E&xit'
```
The 0th element of the `FOR` list is the software name, fixed as `FilesChecker`; The first element is the version number; The second element is the applicable operating system.
The 0th element of the `LANGUAGE` list is the language code, which can be obtained in Python using `locale.getlocale()[0]`; The first element is the friendly name of the language, which will be displayed in the software's language list.

The following is a comparison table of all functions in this software language pack:
|Function Name|Description|Reference Value|
|:-:|:-:|:-:|
|s1()|Software name.|FilesChecker|
|s2()|"Start Chec<u>k</u>" menu item.|Start Chec&k|
|s3()|"Add <u>F</u>ile…" menu item.|Add &File…|
|s4()|"Add C<u>h</u>ecksum…" menu item.|Add C&hecksum…|
|s5()|"<u>O</u>pen Task List…" menu item.|&Open Task List…|
|s6()|"<u>S</u>ave Task List…" menu item.|&Save Task List…|
|s7()|"<u>E</u>xport Check Result…"  menu item.|&Export Check Result…|
|s8()|"<u>C</u>lear List" menu item.|&Clear List|
|s9()|"<u>S</u>etting…" menu item.|&Setting…|
|s10()|"E<u>x</u>it" menu item.|E&xit|
|s11()|"<u>T</u>ask" menu.|&Task|
|s12()|"<u>A</u>bout" menu.|&About|
|s13()|"<u>H</u>elp" menu.|&Help|
|s14()|"Add <u>F</u>ile…" botton.|Add &File…|
|s15()|"Add C<u>h</u>ecksum…" botton.|Add C&hecksum…|
|s16()|"Start Chec<u>k</u>" botton.|Start Chec&k|
|s17()|Column title "No".|No|
|s18()|Column title "Group No".|Group No|
|s19()|Column title "File".|File|
|s20()|Column title "Checksum".|Checksum|
|s21()|"Language list option "Auto".|Auto|
|s22()|Add file dialog box title.|Add File|
|s23()|Add file dialog box wildcard.|All files (*.*)|*.*|
|s24()|Title of the "Setting" dialog box.|Setting|
|s25()|Operation After Completion|Operation After Completion|
|s26()|Options for "Operation After Completion": None|None|
|s27()|Options for "Operation After Completion": Shutdown|Shutdown|
|s28()|Options for "Operation After Completion": Reboot|Reboot|
|s29()|Options for "Operation After Completion": Custom…|Custom…|
|s30()|Automatically Save Check Result|Automatically Save Check Result|
|s31()|Automatically Save Check Result|Automatically Save Check Result|
|s32()|Export check result dialog box title.|Export Check Result|
|s33()|Export check result dialog box wildcard.|Microsoft Excel Comma Separated Values File (*.csv)|*.csv|Text Document (*.txt)|*.txt|All files (*.*)|*.*|
|s34()|Settings option: Routine|Routine|
|s35()|StaticBoxSizer: Language Setting|Language Setting|
|s36(list)|The parameter 'list' is a possible checksum type, and the data type is a list.|Checksum type: ……|
|s37()|Dialog button: <u>A</u>pply|&Apply|
|s38()|"<u>D</u>elete" menu item.|&Delete|
|s39()|Dialogue box content.|The software needs to be restarted to change the language.Are you sure to continue?|
|s40()|Settings option: Language|Language|
|s41()|Reserved.|N/A|
|s42()|"Title of the "Add Checksum" dialog box.|Add Checksum|
|s43()|Reserved.|N/A|
|s44()|Title of the "About" dialog box.|About|
|s45()|Software version information.|FilesChecker v3.1|
|s46()|Dialogue box content.|The language pack is not installed.|
|"s47(pyver, wxver)|Python and wxPython version information.|'Python version: ' + pyver + '    wxPython version: ' + wxver|
|s48()|Open task list dialog box wildcard.|'Text Document (*.txt)|*.txt|All files (*.*)|*.*'|
|s49()|Open task list dialog box title.|Open Task List|
|s50()|Open text document' dialog box title.|Open Text Document'|
|s51()|Text description.|Please select the encoding used for the text document.|
|s52()|Text description.|Preview: |
|s53()|Dialog button: OK|OK|
|s54()|Dialog button: Cancel|Cancel|
|s55()|Text description.|Unable to read file: |
|s56()|Text description.|Error reading task list: |
|s57()|Dialog button: <u>O</u>K|&OK|
|s58()|Dialogue box content.|Task list error: Unsupported algorithm.|
|s59()|Dialogue box content.|Task list error: The data type is not defined.|
|s60()|Save task list dialog box title.|Save Task List|
|s61()|Dialogue box content.|No data can be added in the task list.|
|s62()|Warning dialog box title.|Warning|
|s63()|Dialog button: <u>Y</u>es|&Yes|
|s64()|Dialog button: <u>N</u>o|&No|
|s65()|Dialogue box content.|Verifying. Are you sure to exit?|
|s66()|Information in 'Checksum Calculation'.|Elapsed time: |
|s67()|Information in 'Checksum Calculation'.|Processed: |
|s68()|Information in 'Checksum Calculation'.|Progress: |
|s69()|Information in 'Checksum Calculation'.|Overall progress: |
|s70()|Checksum calculation dialog box title.|Checksum Calculation|
|s71()|Information in 'Checksum Calculation'.|Processing: |
|s72()|Information in 'Checksum Calculation'.|Size: |
|s73()|Data size unit.|bytes|
|s74()|Reserved.|Time: |
|s75(err)|Dialogue box content.|'The error(s) occurred, the following is the error message: \n' + err|
|s76()|"<u>S</u>how Details" menu item.|&Show Details|
|s77()|"Re-Sele<u>c</u>t File" menu item.|Re-Sele&ct File|
|s78()|"<u>E</u>dit Checksum" menu item.|&Edit Checksum|
|s79()|"Copy <u>F</u>ile Address" menu item.|Copy &File Address|
|s80()|"Copy C<u>h</u>ecksum" menu item.|Copy C&hecksum|
|s81()|Error dialog box title.|Error|
|s82()|Status bar content.|Calculating Checksum…|
|s83()|Status bar content.|Checking|
|s84()|Status bar content.|Exporting Check Result: |
|s85()|Status bar content.|Running Command: |
|s86()|Status bar content.|Saving Task List: |
|s87()|Re-select file dialog box title.|Re-Select File|
|s88()|Edit checksum dialog box title.|Edit Checksum|
|s89()|Status bar content.|Has been copied to the clipboard.|
|s90()|Text description.|Run Command: |
|s91()|Dialogue box content.|The setting item "Automatically Save Check Results" is invalid.|
|s92()|Details dialog box title.|Details|
|s93()|Information in 'Details'.|File: |
|s94()|Information in 'Details'.|Checksum: |
|s95()|Information in 'Details'.|Calculation Time: |
|s96()|Information in 'Details'.|Error Message: |
|s97()|Menu item description.|Calculate the checksum and verify it.|
|s98()|Menu item description.|Add one or more files.|
|s99()|Menu item description.|Add Checksum.|
|s100()|Menu item description.|Load the task from a file.|
|s101()|Menu item description.|Save the task to a file.|
|s102()|Menu item description.|Export the Check result to a file.|
|s103()|Menu item description.|Change the settings of the software.|
|s104()|Menu item description.|Exit this software.|
|s105()|Menu item description.|Display software information, version number, and copyright.|
|s106()|StaticBoxSizer: Task List|Task List|
|s107()|Text description.|Use encoding when saving task list:|
|s108()|StaticBoxSizer: Check Result|Check Result|
|s109()|Text description.|Use encoding when exporting check result:|
|s110()|"<u>R</u>estore Default Settings" botton.|&Restore Default Settings|
|s111()|Settings option: File Encoding|File Encoding|
|s112()|An error message.|The user cancelled the operation.|
|s113()|"<u>P</u>ause" botton.|&Pause|
|s114()|"<u>C</u>ontinue" botton.|&Continue|
|s115()|Dialogue box content.|Are you sure you want to cancel?|
|s116()|"Software <u>U</u>pdate…" menu item.|Software &Update…|
|s117()|"Title of the "Software Update" dialog box.|Software Update|
|s118()|Text description.|Current Version：3.0|
|s119(version)|Text description.|Lastest Version：?.?.?|
|s120()|Text description.|Checking for updates…|
|s121()|Text description.|Download progress: |
|s122()|Dialog button: <u>C</u>heck|&Check|
|s123()|Text description.|Connecting…|
|s124()|Dialog button: <u>U</u>pdate|&Update|
|s125()|Text description.|Patch package size: |
|s126()|Text description.|Full package size: |
|s127()|Text description.|Unable to obtain updates, please try again later.|
|s128()|Text description.|remaining|
|s129()|"Work <u>D</u>irectory…" menu item.|Work &Directory…|
|s130()|Check modes.|['Mode 1', 'Mode 2']|
|s131()|"Add <u>I</u>tem…" menu item.|&Add Item…|
|s132()|Menu item description.|Add a item.|
|s133()|"Add <u>I</u>tem…" botton.|&Add Item…|
|s134()|Column title "Expected Checksum".|Expected Checksum|
|s135()|Column title "Results".|Results|
|s136()|Set work directory dialog box title.|Set Work Directory|
|s137()|Dialogue box content.|Switching modes will clear the list. Do you want to continue?|
|s138()|Information in 'Details'.|Expected Checksum: |
|s139()|Status bar content.|Software updates are available.
|s140()|Title of the "Add Item" dialog box.|Add Item|
|s141()|Text description.|File: |
|s142()|Text description.|Expected Checksum: |
|s143()|Text description.|Invalid File|
|s144()|Text description.|Select the file again and try again.|
|s145()|Text description.|Paste or load task list from file.|
|s146()|"Load <u>F</u>ile" botton.|Load &File…|
|s147()|Open task list dialog box wildcard.|All Supported Files (*.md5; *.sha; *.sha1; *.sha256; *.txt)|*.md5; *.sha; *.sha1; *.sha256; *.txt|Text Document (*.txt)|*.txt|All files (*.*)|*.*|
|s148()||When Starting the Software|
|s149()|Text description.|Default check mode: |
