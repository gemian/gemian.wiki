# Email Kube on Debian 9
How to install the latest dev branch of kube/sink on Debian 9.

## Install dependencies
> sudo apt-get install extra-cmake-modules  
> sudo apt-get install libkf5mime-dev libkf5contacts-dev  
> sudo apt-get install liblmdb-dev qtwebengine5-dev  
> sudo apt-get install libgpgmepp-dev libkf5package-dev libgpgme-dev  

## Clone and build dependencies not available in debian 9:

### Flatbuffers
> git clone https://github.com/google/flatbuffers.git  
> cd flatbuffers  
> mkdir build  
> cd build  
> cmake DCMAKE_BUILD_TYPE=Release ..  
> make  
> sudo make install  

### KAsync
> git clone git://anongit.kde.org/kasync.git  
> cd kasync  
> mkdir build  
> cd build  
> cmake ..  
> make  
> sudo make install

### KImap2
> git clone git://anongit.kde.org/kimap2.git  
> cd kimap2  
> mkdir build  
> cd build  
> cmake ..  
> make  
> sudo make install  

## Clone and build Kube & Sink

### Sink
> git clone git://anongit.kde.org/sink.git  
> cd sink  
> mkdir build  
> cd build  
> cmake -DBUILD_DAV=OFF ..  
> make  
> sudo make install  

### Kube
> git clone git:://anongit.kde.org/kube.git  

edit CMakeLists.txt to downgrade ECM required from 5.29 to 5.26: find_package(ECM 5.26.0 REQUIRED NO_MODULE)  

> cd kube  
> mkdir build  
> cd build  
> make  
> sudo make install

### Result

Note: latest git code as of November 2017 builds but fails to run:  
> QQmlApplicationEngine failed to load component  
> file:///usr/local/share/kpackage/genericqml/org.kube.components.kube/contents/ui/main.qml:20 module "org.kube.components.kube" is not installed

TODO: figure out and fix...