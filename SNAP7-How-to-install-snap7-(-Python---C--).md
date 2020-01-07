Use the snap7-Folder found in link ONE DRIVE, copy folder to /home/pi/.

Use command line:

           $ cd snap7-full-1.4.2/build/unix
           $ sudo make -f arm_v7_linux.mk
           $ sudo cp ../bin/arm_v7-linux/libsnap7.so /usr/local/lib/libsnap7.so
           $ sudo cp ../bin/arm_v7-linux/libsnap7.so /usr/lib/libsnap7.so
           $ sudo pip3 install python-snap7

Change in the next file:
           $ sudo nano /usr/local/lib/python3.7/dist-packages/snap7/common.py

Add line with the space bar - Do not use tab key!

          def __init__(self,lib_location=None):
                     lib_location='/usr/local/lib/libsnap7.so' #ADDED LINE
                     if self.cdll: 
                          ....

Download and copy s7.cpp and s7.h to RPI3, obtained from https://github.com/reyanvaldes/S7-cpp-for-Snap7





