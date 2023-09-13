## 在Linux服务器上以普通用户身份安装Python 3.8，并确保在编译Python时启用TLS/SSL支持
1. wget命令下载Python 3.8源代码
`wget https://www.python.org/ftp/python/3.8.12/Python-3.8.12.tgz`
2. 解压并进入源代码目录## # 
`tar xzf Python-3.8.12.tgz
cd Python-3.8.12
`
3. 配置和编译Python
`./configure --prefix=$HOME/python-3.8.12 --with-openssl=/usr/include/openssl
make
`
4. 安装Python
`make install
`
5. 配置环境
`cd ~`
`vim /.bashrc`
`export PATH=$HOME/python-3.8.12/bin`