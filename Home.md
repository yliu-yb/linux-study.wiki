### qsub命令
* 查看节点信息
`pestat |more`
* 查询作业运行状态
`qstat `
> -q  ：列出系统队列信息
> -B  ：列出PBS服务器的相关信息
> -Q ：列出队列的一些限制信息
> -an：列出队列中的所有作业及其分配的节点
> -r  ：列出正在运行的作业
> -f jobid     ：列出指定作业的信息
> -Qf queue：列出指定队列的所有信息

### 安装miniconda
`wget https://repo.anaconda.com/archive/Anaconda3-latest-Linux-x86_64.sh
bash Anaconda3-latest-Linux-x86_64.sh
`

### 在Linux服务器上以普通用户身份安装Python 3.8，并确保在编译Python时启用TLS/SSL支持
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

### 安装miniconda
`wget https://repo.anaconda.com/archive/Anaconda3-latest-Linux-x86_64.sh
bash Anaconda3-latest-Linux-x86_64.sh
`

### 在Linux服务器上以普通用户身份安装Python 3.8，并确保在编译Python时启用TLS/SSL支持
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




# wrf-chem

## env
`
export DIR=/wind1/home/liuy2593/wrf4.0/Build_WRF/libs_intel

export CC=icc

export CXX=icpc

export FC=ifort

export FCFLAGS=-m64

export F77=ifort

export FFLAGS=-m64

export ZLIB=$DIR/zlib

export HDF5=$DIR/hdf5

export LD_LIBRARY_PATH=$HDF5/lib:$LD_LIBRARY_PATH

export PATH=$DIR/netcdf/bin:$PATH

export NETCDF=$DIR/netcdf

export LD_LIBRARY_PATH=$NETCDF/lib:$LD_LIBRARY_PATH

export NETCDF_LIB=$NETCDF/lib:$NETCDF_LIB

export NETCDF_INC=$NETCDF/include:$NETCDF_INC

export PATH=$DIR/mpich/bin:$PATH

`

## zlib
`./configure --prefix=${DIR}/zlib`

## hdf5
`./configure --with-zlib=${ZLIB} --prefix=${HDF5} --enable-hl`

## netcdf-c
`CPPFLAGS='-I${HDF5}/include -I${ZLIB}/include' LDFLAGS='-L${HDF5}/lib -L${ZLIB}/lib' ./configure --prefix=${NETCDF}`

## netcdf-fortran
`CPPFLAGS=-I${NETCDF}/include LDFLAGS=-L${NETCDF}/lib ./configure --prefix=${NETCDF}`

## mpich
`./configure --prefix=${DIR}/mpich`

## libpng
`./configure --prefix=${DIR}/libpng LDFLAGS="-L${ZLIB}/lib -lz"`

## yacc

## flex