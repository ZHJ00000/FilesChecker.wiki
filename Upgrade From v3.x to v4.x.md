ZHJ officially released v4.x on August 2, 2026.

v4.x natively supports more platforms, such as:
- Windows Arm64
- macOS (Apple Silicon Only) 

This article provides targeted solutions for different versions of Windows and software that you are currently using.

---
1. I am using Windows x64 and currently using v3.1.2 or earlier.

    You need to upgrade to v3.1.3 through "Software Update" first.

    ZHJ released patch packages for v3.1.1 and v3.1.2 on August 1st, which can be upgraded to the transitional version v3.1.3 with just a few steps.

    You can also visit [GitHub](https://github.com/ZHJ00000/FilesChecker/releases) to download and install v4.x directly. But if you're using Windows 8.1 or earier，v4.x's installer will prevent your installation, see: [End of support for Windows 8.1](End%20of%20support%20for%20Windows%208.1). 

    If you successfully upgrade into v3.1.3, Please continue reading Section 2. 

    ![](UpgradeFrom3.1.1_en.png)

2. I am using Windows x64 and currently using v3.1.3. 

    If your operating system meets the minimum system requirements for v4.x (Windows 10 (10.0.10240.16384) and later) , The software will push v4.x.

    It should be noted that if your operating system does not meet the minimum system requirements, you will not receive v4.x push notifications. v3.1.3 is the last version supporting Windows 8.1, see: [End of support for Windows 8.1](End%20of%20support%20for%20Windows%208.1). 

    In addition, if you upgrade to v4.x using v3.x's "Software Update", v3.x will coexist with v4.x, and downloading and installing v4.x directly will also be the same. If necessary, you can uninstall v3.x from the Control Panel or Windows Settings.

    You need to reconfigure language, file encoding, and other settings for v4.x. 

    ![](UpgradeFrom3.1.3_en.png)

3. I am using Windows Arm64。
    
    We suggest that you visit [GitHub](https://github.com/ZHJ00000/FilesChecker/releases) to download and install v4.x. 

    We have confirmed that due to issues such as root certificates, v3.x running on Windows Arm64 may not be able to use 'Software Update' properly.
    
    Please download the installation program with the words "arm64". The x64 (or amd64) version of the installation program will prevent you from installing the x64 version of software on a computer with an Arm64 processor.

4. I am using 32-bit Windows.
    
    Sorry, FilesChecker does not support 32-bit Windows, and the same applies to any earlier version.