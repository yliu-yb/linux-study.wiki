1. **下载**
* 创建wrf-chem文件夹  
`mkdir wrf-chem`  
* 进入wrf-chem文件夹  
`cd wrf-chem`  
* 在wrf-chem文件夹内分别下载WRF，WRF-CHEM，WPS，以及WPS所需地形数据  
`wget https://www2.mmm.ucar.edu/wrf/src/WRFV3.9.1.1.TAR.gz`  
`wget https://www2.mmm.ucar.edu/wrf/src/WRFV3-Chem-3.9.1.TAR.gz`  
`wget https://www2.mmm.ucar.edu/wrf/src/WPSV3.9.1.TAR.gz`  
`wget https://www2.mmm.ucar.edu/wrf/src/wps_files/geog_high_res_mandatory.tar.gz`    
* 解压WRF，后得到WRFV3文件夹  
`tar -xzvf WRFV3.9.1.1.TAR.gz`  
* 解压WRF-CHEM，后得到chem文件夹  
`tar -xzvf WRFV3-Chem-3.9.1.TAR.gz`  
* 将chem移动到WRFV3文件夹中  
`mv chem WRFV3/`  
* 解压WPS后得到WPS文件夹  
`tar -xzvf WPSV3.9.1.TAR.gz`  
* 解压geog_high_res_mandatory.tar.gz后得到WPS_GEOG文件夹  
`tar xzvf geog_high_res_mandatory.tar.gz`  
2. build libraries
* 在wrf-chem文件夹内创建Build_WRF文件夹  
`mkdir Build_WRF`
* 进入Build_WRF文件夹  
`cd Build_WRF`  
* 在Build_WRF文件夹内下创建LIBRARIES文件夹  
`mkdir LIBRARIES`  
* 进入在LIBRARIES文件夹  
`cd LIBRARIES`  
* 在LIBRARIES文件夹内下载WRF-Chem所需的第三方库  
`wget https://www2.mmm.ucar.edu/wrf/OnLineTutorial/compile_tutorial/tar_files/mpich-3.0.4.tar.gz`   
`wget https://www2.mmm.ucar.edu/wrf/OnLineTutorial/compile_tutorial/tar_files/netcdf-c-4.7.2.tar.gz`    
`wget https://www2.mmm.ucar.edu/wrf/OnLineTutorial/compile_tutorial/tar_files/netcdf-fortran-4.5.2.tar.gz`    
`wget https://www2.mmm.ucar.edu/wrf/OnLineTutorial/compile_tutorial/tar_files/jasper-1.900.1.tar.gz`    
`wget https://www2.mmm.ucar.edu/wrf/OnLineTutorial/compile_tutorial/tar_files/libpng-1.2.50.tar.gz`    
`wget https://www2.mmm.ucar.edu/wrf/OnLineTutorial/compile_tutorial/tar_files/zlib-1.2.11.tar.gz`     
* 设置临时环境变量  
`export DIR=/_**your_dir**_/wrf-chem/Build_WRF/LIBRARIES`  
`export CC=gcc`  
`export CXX=g++`  
`export FC=gfortran`  
`export FCFLAGS=-m64`  
`export F77=gfortran`  
`export FFLAGS=-m64`  
`export JASPERLIB=$DIR/grib2/lib`  
`export JASPERINC=$DIR/grib2/include`    
`export LDFLAGS=-L$DIR/grib2/lib`    
`export CPPFLAGS=-I$DIR/grib2/include`  
`export PATH=$DIR/netcdf/bin:$PATH`  
`export NETCDF=$DIR/netcdf`  
`export LIBS="-lnetcdf -lz"`  
`export PATH=$DIR/mpich/bin:$PATH`  
`export WRF_CHEM=1`  
`export WRF_KPP=1`  
`export FLEX_LIB_DIR=$DIR/flex/lib`  
`export YACC='/usr/bin/yacc -d'`  
* 解压，编译、安装netcdf

  



