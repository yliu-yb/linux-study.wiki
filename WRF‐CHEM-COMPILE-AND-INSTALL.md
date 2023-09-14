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


