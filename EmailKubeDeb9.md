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

The listed [dependencies](http://kube.readthedocs.io/en/latest/requirements/#dependencies) suggests Qt 5.2 is all that is required, turns out this is not the case. Debian 9 comes with Qt 5.7.1, which is lacking a couple of things that Kube makes use of.

We would need roll back to QtQuick.Controls 2.0:
```
components/kube/contents/ui/PeopleView.qml (from 2.1)
framework/qml/SelectableItem.qml (from 2.2)
framework/qml/TextEditor.qml (from 2.2)
```
Find alternatives to the use of Controls2.StackView.onActivated in:
```
components/kube/contents/ui/Kube.qml
components/kube/contents/ui/PeopleView.qml
```
Remove api call that is not available keyNavigationEnabled this is by default bound to 'interactive' so that could be used instead:
```
framework/qml/GridView.qml
```
Note: Some of these API's are reported to be available from Qt 5.7, but clearly the documentation is wrong or debian packagers did something wrong when they built the claimed source. Apt reports - qtbase-opensource-src (5.7.1+dfsg-3)