>  install Xcode

    - Click your [App Store], search [Xcode] and install it
    - Open the [Terminal], run [$ xcode-select --install] and click [install] in pop-up window

>  install MacPorts

    - https://www.macports.org/install.php
    - Must choice the installer of MacPorts with your Mac version
    - You need 14.6MB free space for MacPorts
    - Open the new window of [Terminal] and run [$ port version]

>  install OpenCV
    
    - Download the latest version of OpenCV.
    - https://sourceforge.net/projects/opencvlibrary/
    - Unzip the downloaded file and move it like /Users/[user_name]/Documents/XCode/opencv-3.1.0

>  build OpenCV

    - $ sudo port -v selfupdate
    - $ sudo port install subversion
    - $ sudo port install cmake
    - $ cd /Users/jong/Documents/XCode/opencv-3.1.0
    - $ cmake -G "Unix Makefiles"
    - $ make -j8
    - $ sudo make install
    - $ sudo port install opencv
    - You have to confirm the files in [/opt/local/include/opencv] and [/opt/local/lib]
    - The libary files' name is like "libopencv*.dylib"

>  make test project

    - Open XCode
    - Select 'Create a new project'
    - Select 'OS X' > 'Command Line Tool'
    - 