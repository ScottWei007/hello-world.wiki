# 在centos7上安装nginx步骤 # 
##  centos7的yum未收录nginx，因此需要手动设置repo。 ## 
 1. 先创建repo文件: vi /etc/yum.repos.d/nginx.repo 
 2.  接着在文件中添加这些内容：  
[nginx] <br>
name=nginx repo  <br>
baseurl=http://nginx.org/packages/OS/OSRELEASE/$basearch/  <br>
gpgcheck=0  <br>
enabled=1 <br>
## 安装nginx ##
1. 安装： yum install nginx
2. 启动：nginx
3. 测试：nginx -t
## 端口和防火墙 ##
1. 查看端口是否开启：netstat -ant|grep :80
2. 关闭防火墙:  systemctl stop firewalld.service
3. 或者在防火墙添加端口： -A INPUT -m state --state NEW -m tcp -p tcp --dport 80 -j ACCEPT
## 验证 ##
在浏览器输入服务器ip：80访问到“Welcome to nginx!”欢迎界面表示ok。