repost from :
https://ferrancasanovas.wordpress.com/2014/01/27/airprobe-setup/
*with some editing

Airprobe Install:
The following link is the one I have used to compile and install correctly Airprobe but I have changed some steps because of they are not updated. This is the link of the RTL-SDR blog: http://www.rtl-sdr.com/rtl-sdr-tutorial-analyzing-gsm-with-airprobe-and-wireshark/
This is has an interesting pdf docuemnt which explains what is exactly GNU Radio and Airprobe and what they are used for. Also this link summarizes the steps to compile Airprobe: http://www.data.ks.uni-freiburg.de/download/comsysSS12/7.Lecture_2012-06-15/exercise06-Analyse.pdf

Another link to follow the steps is the next one: http://sdrlatino.wordpress.com/2013/07/14/instalacion-y-uso-de-airprobe/

It’s important to notice that you must have GNU Radio compiled, installed and running correctly to get Airprobe running too. So if you don’t have it, go to my other thread and install GNU Radio first.

Ok, so I suppose you have GNU Radio installed and let’s begin with the compilation of Airprobe. Open a command terminal and give it sudo privileges.
It’s allways better to have sudo privileges with this kind of compilations:

cd Documents/SDR/

(To enter in the same directory that I create for the GNU Radio which is named SDR).

mkdir airprobe
cd airprobe
sudo su

(and enter the password)

Before beginning, install the necessary dependencies * it should be done when installing gnuradio:

apt-get install git-core autoconf automake libtool g++ python-dev swig
 libpcap0.8-dev

Some more dependencies are needed:

apt-get install gnuradio gnuradio-dev cmake git libboost-all-dev 
libusb-1.0-0 libusb-1.0-0-dev libfftw3-dev swig python-numpy

***add another dependencies "sudo apt-get install libpcsclite-dev" for supporting libomoscore installation

I don’t know if all these dependencies are required but to be sure install all these packages and there will be no problems if GNU Radio is well-compiled.

git clone git://git.osmocom.org/libosmocore.git

This will download the directory on github with all the necessary things to compile libosmocore. First of all we must compile libosmocore:

cd libosmocore
autoreconf –i
./configure
make
sudo make install
sudo ldconfig

Now we have to install Airprobe downloading the updated directory:

git clone git://git.gnumonks.org/airprobe.git

(inside the directory of SDR but out of the libosmocore directory)

cd airprobe

(we can see that a second folder with the name “airprobe” is created inside the first folder)

Gsmdecoder and gsm-receiver are tools of Airprobe.

Install gsmdecoder:

cd gsmdecode
./bootstrap
./configure
make

Install gsm-receiver:

cd gsm-receiver
./bootstrap
./configure
make

Now we are going to test Airprobe:

download this test file (cfile):
 https://mega.co.nz/#!a5ZUgYKI!N1R6bCdMRGDW-66D2yj2hSjbPQgbJ8sMlB3xPup5yus

copy that file to /airprobe/gsm-receiver/src/python directory, then run:
./go.sh "cfile"

if installation is well, the packet would be shown in wireshark
