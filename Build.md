
## Build the package (Instructions for compiling on OS X, tested on OS X 10.15. macOS Catalina)

```
brew install tesseract opencv log4cplus

# Clone the latest code from GitHub
git clone https://github.com/openalpr/openalpr.git

# Setup the build directory
cd openalpr/src
mkdir build
cd build

# setup the compile environment
# add flag : CMAKE_MACOSX_RPATH 
cmake .. -DCMAKE_INSTALL_PREFIX:PATH=/usr/local -DCMAKE_INSTALL_SYSCONFDIR:PATH=/etc -DCMAKE_MACOSX_RPATH=true

# compile the library
make

# Install the binaries/libraries to your local system (prefix is /usr/local)
sudo make install

# Copy alpr -- Not Needed here -- needs further testing
cp alpr alprd /usr/local/bin

# copy runtime_data - Not Needed here -- needs further testing
#mkdir /usr/local/share/openalpr
#cp -r ../../runtime_data /usr/local/share/openalpr/

# Test the library
wget http://i.imgur.com/pjukRD0.jpg -O lp.jpg
alpr lp.jpg
```

**NOTICE:**
Please refer to [this issue](https://github.com/openalpr/openalpr/issues/658) if you can't compile.