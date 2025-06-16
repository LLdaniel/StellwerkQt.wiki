### 5. [Host] Get Qt6
```bash
# clone qt repo
cd ~/raspi
git clone "https://codereview.qt-project.org/qt/qt5"
cd qt5/

# use 6.8 LTS tag, currently 6.8.3
git checkout 6.8.3
perl init-repository --module-subset=qtbase,qtsvg,qtqa,qtwayland -f

# build qt-host
cd ../qthost-build
cmake ../qt5/ -GNinja -DCMAKE_BUILD_TYPE=Release -DQT_BUILD_EXAMPLES=OFF -DQT_BUILD_TESTS=OFF -DCMAKE_INSTALL_PREFIX=$HOME/raspi/qt-host
cmake --build . --parallel 8
cmake --install .
```