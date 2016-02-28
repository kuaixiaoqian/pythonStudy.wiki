### 后台运行脚本 


> monitor.sh &            --shell终端断掉脚本就停止运行了

> nohup command &         --不挂断的执行程序

> setsid command &        --关闭shell终端，命令继续后台运行   
  
> (monitor.sh &)          --关闭shell终端，命令继续后台运行

> disown -h %1

# 参考链接
[linux后台运行命令](http://blog.csdn.net/qujinhua19851006/article/details/8064646 )

[Linux下ps查找进程用kill终止命令](http://os.51cto.com/art/200905/125605.htm)

[SCP 命令](http://www.cnblogs.com/hitwtx/archive/2011/11/16/2251254.html)

[Linux 进程状态 说明](http://blog.csdn.net/tianlesoftware/article/details/6457487)

[利用Linux命令行进行文本按行去重并按重复次数排序](http://blog.csdn.net/xia7139/article/details/11714515)

[实例详细说明linux下去除重复行命令uniq](http://blog.51yip.com/shell/1022.html)

[Linux：使用awk命令获取文本的某一行，某一列  ](http://blog.163.com/yuanwuhen@126/blog/static/16671908420129111443343/)

[最常用的linux命令wget，wget使用方法](http://www.360doc.com/content/11/0526/22/606382_119642374.shtml)