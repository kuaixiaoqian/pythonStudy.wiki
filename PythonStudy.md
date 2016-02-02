#python学习基础
#参考链接：
[Python正则表达式指南](http://www.cnblogs.com/huxi/archive/2010/07/04/1771073.html)

[Python正则表达式匹配中文](http://blog.csdn.net/gatieme/article/details/43235791)

[字符串](http://www.wklken.me/posts/2013/03/10/python-base-string.html)

[对列表中的字符串，按字符串长度排序](http://blog.csdn.net/nrs12345/article/details/4895444)

[Python字符编码详解](http://www.cnblogs.com/huxi/articles/1897271.html)

[Python 异常处理](http://www.runoob.com/python/python-exceptions.html)

[python 如何计算时间差](http://blog.csdn.net/dingyaguang117/article/details/7604365)

[Python函数中的局部变量和全局变量](http://c.biancheng.net/cpp/html/1827.html)

[python时间操作](http://5iqiong.blog.51cto.com/2999926/1110951)

[python对文件进行读写操作](http://sucre.blog.51cto.com/1084905/382760)

[PYTHON IDE —— PYDEV的一些个性化设置](http://smilejay.com/2011/12/pydev_configuration/)

[python操作Excel读写--使用xlrd](http://www.cnblogs.com/lhj588/archive/2012/01/06/2314181.html)

[Python os模块常用部分功能总结](http://developer.51cto.com/art/201003/186045.htm)
## 1. 获取 参数
```python
    import sys
    print sys.argv[1]
```
## 2. 删除文件
```python
   import os
   os.remove(targetFile)
```
## 3. 读文件
```python
    import sys
    f1=open("text.txt","r")
    for line in f1:
	dosoming...
```
## 4. 写文件
```python
   import sys
   fout2=open("test.txt","w")
   print >>fout2,"%s\t%s\t%s"%("nihao","niubi","ya")
```

##5. 遍历列表
```python
   import sys
   listtest=["省","市","县"]
   for word in listtest:
       print word
```
##6. 遍历 字典
```python
   import sys
   dictfre={}
   for keyw in dictfre.keys():
      print  dictfre[keyw]
```
## 7. 查找 字符是否在列表

```python
   import sys
   listtest=["省","市","县"]
   print   keyw in listtest:
```
## 8. 正则匹配中文
匹配中文有两个注意事项：1.将“带匹配汉字”转码为“Unicode”;2.正则表达式要添加：“u”关键字
```python
   import sys
   import re
   hangye="重庆市新厦房地产开发有限公司"
   match=re.split(ur'[房地产]',hangye.decode("utf-8"))
   if len(match)>1:
       name=match[0].encode("utf-8")	
       angye=match[1].encode("utf-8")	
       print name,angye
```
