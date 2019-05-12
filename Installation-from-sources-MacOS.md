_Note: Although it is possible to build the mark-up tool for MacOS - installing dependencies is not so well tested as for Linux installation._

- Install building dependencies
```Shell
brew install cmake git python3
```

- Install app dependencies
```Shell
pip3 install torchvision torch numba filterpy opencv-python
brew install boost opencv qt5
```

- Build app
```Shell
git clone https://github.com/stasysp/markup_tool
cd markup_tool
mkdir build
cd build
cmake ..
make
```
- Download weights
```Shell
wget https://pjreddie.com/media/files/yolov3.weights -O data/models/yolo3/yolov3.weights
```

- From ../build/ run app
```Shell
./markup_tool
```
