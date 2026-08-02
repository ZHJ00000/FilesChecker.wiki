FilesChecker allows you to load task lists from files and save task lists to files.

Use the menu bar -> Open Task List… to load the task list from a file.

Save the task list to a file through the menu bar ->Export Task List (S).
<br/><br/><br/>
Syntax description of the task list file for Mode 1:

Example file:
```
<code: UTF_8>
SHA-256
<file>
H:\zh-cn_windows_10_business_editions_version_22h2_updated_dec_2024_x64_dvd_adaf6ffc.iso
<hash>
8d200f6d1b733af0228a26f24247f9f20351cd7ef650be368ca809a0096343cb
<file>
H:\zh-cn_windows_10_consumer_editions_version_22h2_updated_nov_2024_x64_dvd_3eeacab9.iso
<hash>
c0c4bf1c431e1dbcc734dbd0f20532a2472cf2d1abd428706860434034112462
<file>
H:\zh-cn_windows_11_business_editions_version_24h2_updated_dec_2024_x64_dvd_787617fe.iso
<hash>
1837f6b24e5e566c464e5616fb93dd8d7d09e50f0eed645f0b86900019c345b6
<file>
H:\zh-cn_windows_11_consumer_editions_version_24h2_updated_dec_2024_x64_dvd_b146c3af.iso
<hash>
d3bd927fc85ec5a4606cf5b8af17cc1a0fe849ccc68b84e067abeed4990ca1b3

```
The first line declares the file encoding (In v3.x, the file encoding declaration format is ` # coding=UTF-8 `). When there is a file encoding declaration, the file validator will attempt to read the file using that encoding; If there is a BOM in the text document (such as the `00 00 FE FF` in UTF_32_BE), the software will prioritize reading it; If there is no file encoding declaration or file decoding failure, a dialog box will open to select the encoding.

![](https://s3.bmp.ovh/imgs/2025/01/17/b52599e3b1886294.png)

The second line declares the algorithm, such as MD5, SHA-1, or SHA-256. This line is required, missing this declaration will result in an error.

Before adding the first object, the object type must be declared, either as a file or a checksum `<File>` is a file and `<Hash>` is the checksum.

If the next object has a different type than the previous object, the object type should be declared again.

If you need to change the file encoding used to save the task list, go to the menu bar -> Setting -> File Encoding, or press`<Ctrl+Alt+S>`to open Settings and select the "File Encoding" tab to change the file encoding used to save the task list.

![](https://s3.bmp.ovh/imgs/2025/01/17/82ef61c5d5e85eed.png)

In Mode 2 (v3.1 and subsequent versions), you can directly read md5, sha, and other record files and corresponding hash value files.
![](https://s3.bmp.ovh/imgs/2025/06/14/74c40bcbb14b3e08.png)