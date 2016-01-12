### this is a level-3 header ###
>   引用的内容

1.  I am ordered list item 1...
2.  So I should be item 2!?

[test](http://example.net "optional title")

![img](http://example.net/img.png "optional title")

_语气很重的文本_ 以及 **语气更重的文本**
```python
    # encoding=utf-8
    import jieba

    seg_list = jieba.cut("我来到北京清华大学", cut_all=True)
    print("Full Mode: " + "/ ".join(seg_list))  # 全模式

    seg_list = jieba.cut("我来到北京清华大学", cut_all=False)
    print("Default Mode: " + "/ ".join(seg_list))  # 精确模式

    seg_list = jieba.cut("他来到了网易杭研大厦")  # 默认是精确模式
    print(", ".join(seg_list))

    seg_list = jieba.cut_for_search("小明硕士毕业于中国科学院计算所，后在日本京都大学深造")  # 搜索引擎模式
    print(", ".join(seg_list))
```
python 学习
1. python 删除文件

2. python 读文件

3. python 写文件

4. python 正则删除

5. 遍历列表

6. 遍历 字典

7. 查找 字符是否在列表

8. python获取 参数
                                                                           

         print sys.argv[1]