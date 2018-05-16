Installation
============

This project depends on [python 3.6](https://www.python.org/downloads/).  You will need to install it if you haven't already.

Clone or download the source from the [didery Github repo](https://github.com/reputage/didery.git) and install it:
```
$ pip3 install -e /path/to/didery
```
Install node and npm on your system.  You can find instructions [here](https://nodejs.org/en/download/). Or if you use Ubuntu run this command:
```
$ sudo apt install npm
```
Then run these commands:
```
cd /path/to/didery/src/didery/static/
npm install
```

A common issue with running the software is that your system doesn't have libsodium 13 or greater installed. Run these commands and try again:

Mac
```
$ brew install libsodium
```  
Linux
```
$ wget https://download.libsodium.org/libsodium/releases/libsodium-1.0.13.tar.gz  
$ tar -zxvf libsodium-1.0.13.tar.gz  
$ cd libsodium-1.0.13  
$ ./configure  
$ make && make check  
$ sudo make install  
```

Hosting The Server
==================

The didry micro web service is run via the didery daemon that is installed with the pip3 install above.

To run the daemon, execute the following from the command line after first changing the -f argument to point to the appropriate location on your disk.

```
$ didery -f /path/to/didery/src/didery/flo/main.flo -b didery.core
```
After running the command a WSGI compatible [Valet](https://github.com/ioflo/ioflo/blob/master/ioflo/aio/http/serving.py) server will have been spun up to listen for web requests on port 8080.

You can manage the backend from your browser by going to [localhost:8080](localhost:8080).