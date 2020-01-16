To save time and effort, pre-compiled versions of opencv are available with raspbian buster and python3.7 and python2.7, check what version is required and copy folder in raspberry in /home/pi/.

Install packages needed to run opencv:

     $ sudo apt-get install build-essential cmake pkg-config
     $ sudo apt-get install libjpeg-dev libtiff5-dev libjasper-dev libpng12-dev
     $ sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
     $ sudo apt-get install libxvidcore-dev libx264-dev
     $ sudo apt-get install libgtk2.0-dev libgtk-3-dev
     $ sudo apt-get install libcanberra-gtk*
     $ sudo apt-get install libatlas-base-dev gfortran

Open command line and navigate to opencvx.x/build . In command line type the following: (It should take less than 5 minutes.)

      $ sudo make install
      $ sudo ldconfig. 

This will install OPENCV and will be usable for C++ and python. For c++ no other steps are required and must check wether installation went without problems, for python we must ensure the cv2.so file is where it's supposed to be. In directory, navigate to /usr/local/lib/python3.7/ if there are 2 folders named site-packages and dist-packages follow next instructions, if there is only one folder no other steps are required.

For other python versions name file and folder will be different

      $ sudo mv cv2.cpython-37m-arm-linux-gnueabihf.so cv2.so
      $ sudo cp -r /usr/local/lib/python3.7/site-packages/cv2 /usr/local/lib/python3.7/dist-packages/cv2
