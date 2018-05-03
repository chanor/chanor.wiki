# 从0到1搭建环境
## 装python 3.0以上
1. 首先下载源tar包
wget http://www.python.org/ftp/python/3.6.5/Python-3.6.5.tgz

2. 下载完成后到下载目录下，解压
tar -xzvf Python-3.6.5.tgz

3. 进入解压缩后的文件夹
cd Python-3.3.0

4. 在编译前先在/usr/local建一个文件夹python3（作为python的安装路径，以免覆盖老的版本）
mkdir /usr/local/python3
　　
5. 开始编译安装
./configure --prefix=/usr/local/python3
make
make install

6. 此时没有覆盖老版本，再将原来/usr/bin/python链接改为别的名字
mv /usr/bin/python /usr/bin/python2
　　
7. 再建立新版本python的链接
ln -s /usr/local/python3/bin/python3/usr/bin/python
　　
这个时候输入
python -V
　　
就会显示出python的新版本信息
[idolaoxu@localhost home]# python -V
Python 3.3.0

作者：IDO老徐
链接：https://www.jianshu.com/p/e422ea96c376
來源：简书
著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。
2、装