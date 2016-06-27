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

    - Open XCode program.
    - Select 'Create a new project'.
    - Select 'OS X' > 'Application' > 'Command Line Tool'.
    - Submit the name of project and so on.
    - Select 'C++' as programming language.
    - Click the project (1 target, OS X SDK 10.10) of left side menu bar.
    - Click 'All' button in menu bar.
    - 'Build Settings' > 'Search Paths' > 'Header Search Paths', add '/opt/local/include'.
    - 'Build Settings' > 'Search Paths' > 'Library Search Paths', add '/opt/local/lib'.
    - 'Build Settings' > 'Deployment' > 'OS X Deployment Target', change it to 'compiler default'.
    - Right click the project (1 target, OSX SDK 10.10), click 'New group'.
    - Name it 'openCV Framework', right click it and click 'Add files to [project name]...'
    - Add files libopencv*.dylib in /opt/local/lib.

>  Testing code

    - #include <iostream>
    - #include <opencv2/opencv.hpp>
    - 
    - int main(int argc, const char * argv[]) {
    -     // insert code here...
    -     std::cout << "OpenCV Version " << CV_VERSION << std::endl;
    -     
    -     IplImage *img = cvCreateImage(cvSize(100,200), IPL_DEPTH_8U, 3);
    -     
    -     cvNamedWindow("Image:", CV_WINDOW_AUTOSIZE);
    -     cvShowImage("Image:", img);
    -     
    -     cvWaitKey(0);
    -     cvDestroyWindow("Image:");
    -     cvReleaseImage(&img);
    -     
    -     return 0;
    - }
    - // You can see one window which left color is black and right color is white.
    - // Also you can see the version of openCV in terminal of Xcode.