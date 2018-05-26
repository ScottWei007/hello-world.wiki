1. 首先在服务器上执行top命令,查看CPU最高的java进程pid （执行top $(ps -e | grep java | awk '{print $1}' | sed 's/^/-p/')只显示java进程）
2. 执行 top -H -p pid命令,查看该进程的线程列表,找出占用cpu最高的线程id,将线程id转成16进制.
3. 最后通过jstack查找出该进程具体在执行什么 : jstack  进程id|grep "线程id的16进制格式" 
