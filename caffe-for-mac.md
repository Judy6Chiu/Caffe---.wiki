* 前言

问：其实网上已经有很多mac装caffe的文章了，为什么还要重复“造车”呢？

答：因为我自诩装软件从来不虚的人照着网上的教程装都跪了。。。坑挺多的。。。

由于项目需求，我需要使用caffe去做一个东西，然后我就跟caffe杠上了。。。

由于iMac显卡是A卡，所以用不了CUDA加速，这里就装CPU-ONLY版的caffe了

（PS：本文使用CMake安装）

* 安装前奏

官方文档说要装什么libstdc++去编译安装，然而实测并不需要~

*安装Homebrew

打开你的terminal~输入

/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
安装CMake

去官网下载安装即可，DMG格式直接双击安装https://cmake.org/download/

* 安装依赖

terminal输入

for x in snappy leveldb gflags glog szip hdf5 lmdb homebrew/science/opencv;
do
    brew uninstall $x;
    brew install --fresh -vd $x;
done
brew uninstall --force protobuf; brew install --with-python --fresh -vd protobuf
brew uninstall boost boost-python; brew install --fresh -vd boost boost-python
安装Caffe

前面都是下载一些依赖现在才正式开始安装caffe

* 下载caffe源码

这里直接用git去clone

git clone https://github.com/BVLC/caffe.git
cd caffe
cp Makefile.config.example Makefile.config  
其实我们用的CMake不用改Makefile.config可是心理作用还是改一下吧，找到Makefile.config（刚copy出来的）搜索CPU_ONLY :＝ 1 ，取消注释

* 安装caffe

mkdir build
cd build
cmake ..
咦~ cmake: command not found 明明装了呀，好吧，没配变量~

* terminal输入

export PATH=/Applications/CMake.app/Contents/bin:$PATH
当然，可能你的路径跟我不同，酌情修改~

再次运行cmake .. ,咦~怎么CPU_ONLY还是OFF

前面说了~CMake改Makefile没用，所以我们需要手动去CMakeCache.txt中搜索CPU_ONLY:BOOL＝，改成CPU_ONLY:BOOL＝ ON。打开CaffeConfig.cmake, 找到set(CPU_ONLY, OFF)，同样改成ON。
现在开始安装了~

make all
make runtest
make pytest
好了，好多教程到这里就没了，然后你会发现。。。咦。。。明明装了caffe。。为什么还是No module named caffe 这个其实是caffe没加到Python路径上的问题

mkdir ~/python
cd caffe
mv /python/caffe ~/python
最后一步把caffe加入Pythonpath，我们直接写入bash_profile里

open ~/.bash_profile
export PYTHONPATH=~/python:$PYTHONPATH       #这句话加到bash_profile里，路径做相应的改变就好
重启mac~KO Caffe！！

* 参考

https://github.com/BVLC/caffe/issues/2757
https://github.com/BVLC/caffe/issues/263
https://github.com/BVLC/caffe/issues/2241
http://caffe.berkeleyvision.org/install_osx.html

作者：Jcme丶Ls
链接：http://www.jianshu.com/p/cc16e2977e27
來源：简书
著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。