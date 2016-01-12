#python学习基础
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

python 正则删除
 print sys.argv[1]