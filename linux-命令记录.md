1. 如要将a.txt的内容拷贝到b.txt中，可以执行如下步骤：
    用vim打开b.txt。将光标定位到要复制插入的位置，然后进入命令模式中输入:r!cat a.txt
2.  chgrp：改變所屬群組；chown：改變檔案擁有者；chmod文件权限：  分別是owner/group/others三種身份各有自己的read/write/execute權限，r:4，w:2，x:1，比如： -rwxr-xr-- ，那麼權限的分數就成為 [4+2+1][4+0+1][4+0+0]=754    chmod 754
3.  touch :修改檔案時間或建置新檔。 

