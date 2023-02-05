# Building Photo2Building:
## requires:
- Nvidia CUDA capable GPU
- Cmake
- Seems most likely to work on Ubuntu 18.04 LTS but maybe an older version could work but several libraries like Caffe would need compiling from source instead of apt-get (can't use more recent because apt-get doesn't find caffe) **Update: use 18.04 LTS, otherwise you'll be in compilation hell with various unsupported packages. Update 2: definitely use 18.04 LTS, if you try to compile Caffe, it requires GCC 6 which doesn't exist for any recent versions of Ubuntu. If you add the archive repos to try and force install it from apt it won't do it because the repos lack release files**


## steps:
1. clone repo (```git clone https://github.com/ManushB/photo2bldg.git```)
2. checkout standalone commit as opposed to docker (```git checkout c97830```)
3. open the project in Clion
4. when opening the project add a debug and release build when prompted
5. open CMakeLists.txt
6. for each find_package([package name]) install the package (e.g. qt5, opengl, GLEW, CUDA, Caffe, etc). To my knowledge all can be installed with apt-get and cmake's find_package just locates the installation without config. Some of these packages are hard to install hence Ubuntu 18.04 which can apt-get most of them
7. after correctly installing each package, the package not found error produced by Cmake should dissapear
8. once all are installed profit