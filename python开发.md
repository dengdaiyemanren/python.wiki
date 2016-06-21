
## python教程 ##

http://www.liaoxuefeng.com/wiki/001374738125095c955c1e6d8bb493182103fac9270762a000  
### 提升python的方法 ###
http://www.ctocio.com/ccnews/19793.html

## python安装 ##

下载python: https://www.python.org/downloads/release/python-350/
下载continuum python：https://www.continuum.io/downloads
## eclipse插件安装 ##

下载包:
http://sourceforge.net/projects/pydev/?source=typ_redirect

安装pydev:
http://pydev.org/updates 

配置好python解释器的路径
## 安装依赖包 ##
>pip install -r requirements.txt

## scrapy包安装 ##
安装指南:

http://scrapy-chs.readthedocs.org/zh_CN/latest/intro/tutorial.html

依赖： 

1. pip(默认集成了) 
从 https://pip.pypa.io/en/latest/installing.html 安装 pip

2. 执行命令          
>  pip install Scrapy

3. libxml2 libxslt 安装
https://pypi.python.org/simple/lxml/下载
lxml-3.4.4.win-amd64-py2.7.exe

## 安装mysql ##
出现错误：
ImportError: No module named MySQLdb

下载地址：
http://www.codegood.com/archives/129

## 错误1 ##
no module named win32api

下载pywin32:
pywin32-219.win-amd64-py2.7

http://sourceforge.net/projects/pywin32/?source=typ_redirect

## scrapy学习 ##
参考URL:
http://segmentfault.com/a/1190000000583419

初始化工程

>  scrapy startproject tutorial
   
目录结构
<pre>
├── scrapy.cfg
└── tutorial
    ├── __init__.py
    ├── items.py
    ├── pipelines.py
    ├── settings.py
    └── spiders
        └── __init__.py
</pre>

运行项目
>  scrapy crawl hq

保存数据
> scrapy crawl hq -o items.json
