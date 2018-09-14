1. 如要将a.txt的内容拷贝到b.txt中，可以执行如下步骤：
    用vim打开b.txt。将光标定位到要复制插入的位置，然后进入命令模式中输入:r!cat a.txt
2.  chgrp：改變所屬群組；chown：改變檔案擁有者；chmod文件权限：  分別是owner/group/others三種身份各有自己的read/write/execute權限，r:4，w:2，x:1，比如： -rwxr-xr-- ，那麼權限的分數就成為 [4+2+1][4+0+1][4+0+0]=754    chmod 754
3.  touch :修改檔案時間或建置新檔。 
4. 查看端口：netstat –apn  
   或者查看具体端口：netstat –apn | grep 8080  
   查看被占用端口线程好 ：ps -aux | grep java，
   或者直接：ps -aux | grep pid 
5. 强行删除：rm -rf  
6. 添加用户：useradd -m 用户名  然后设置密码  passwd 用户名
  删除用户：userdel  -r  用户名删除用户 userdel git groupdel git
7. 后台运行：nohup java -jar demo-0.0.1-SNAPSHOT.jar  &
8. jobs 查看当前有多少在后台运行的命令
9.  查看虚拟内存:free ；
    创建一个1个G的SWAP交换区空白文件:dd if=/dev/zero of=/swap bs=1M count=1024 ；
    使用文件作为swap交换区: mkswap -f /swap ；
    启用刚才创建的Swap文件: swapon /swap  ；
    开机自动启用swap文件交换区，修改/etc/fstab文件 ： /swap swap swap defaults 0 0   ；
    命令关闭swap（关闭swap后删除对应的swap文件即可删除swap交换区）： swapoff /swap  
10. 查找文件中的文本： grep ‘test’ d* （grep '文本' 文件名）；  
    查找文件：find / -name httpd.conf　　#在根目录下查找文件httpd.conf，表示在整个硬盘查找 find . -name 'srm*' 　　#表示当前目录下查找文件名开头是字符串‘srm’的文件。修改文件名： mv a.txt b.txt

