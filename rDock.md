![rdock](http://rdock.sourceforge.net/wp-content/uploads/2013/11/rdock_web1.jpg)

(image from: rdock.sourceforge.net)

> rDock is a fast and versatile Open Source docking program that can be used to dock small molecules against proteins and nucleic acids. It is designed for High Throughput Virtual Screening (HTVS) campaigns and Binding Mode prediction studies.

Adres: http://rdock.sourceforge.net/

## Instalacja na zajęciach

## Kompilacja i instalacja w domu

* `sudo apt-get install csh gcc-4.4 g++ make libcppunit-1.13-0 libcppunit-dev libpopt0 libpopt-dev`
* `mkdir rdock`, `cd rdock`
* `svn checkout svn://svn.code.sf.net/p/rdock/code-0/trunk rdock-code-0`
* `cd rdock-code-0/build`
* `make linux-g++-64`
