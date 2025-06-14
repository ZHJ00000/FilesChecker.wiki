Starting from v3.1, FilesChecker provides a new verification mode.
Mode 1 is a pattern that has been used since the release of FilesChecker v1.0. It treats each file and checksum as an object, allowing you to check whether the data of several files is consistent.
![](https://s3.bmp.ovh/imgs/2025/06/14/b47aba98391623ac.png)
In order to be compatible with md5, sha and other record files and corresponding hash value files, FilesChecker provides Mode 2, which can directly read files similar to the following to batch add files.
```
7c897c2167f77748644493434066ae04  ./.disk/base_components
d41d8cd98f00b204e9800998ecf8427e  ./.disk/base_installable
ca59e84c56b9f8367276f899f722646a  ./.disk/cd_type
d41d8cd98f00b204e9800998ecf8427e  ./.disk/id/2d49b66b-a7d2-4cab-8b47-eab491e378c6
9e7312aa91acae7ffdc31228532ac93b  ./.disk/info
cf127d3cfd378c6211eb82f227638e40  ./.disk/udeb_include
4b69c9ae08e476b8321e26ee2ba8e1dc  ./EFI/boot/bootia32.efi
0d88ec022e9af4fa8c045420bef56d9b  ./EFI/boot/bootx64.efi
84bacde6f3308763e95321ddb017143b  ./EFI/boot/grubia32.efi
62ff1ee5b75b4565f609043c4b1da759  ./EFI/boot/grubx64.efi
```
![](https://s3.bmp.ovh/imgs/2025/06/14/49b36deb2d8d58b3.png)