Build Notes:

Rebuild node-serialport from p5.serialport:

`sudo HOME=~/.electron-gyp node-gyp rebuild --target=1.4.1 --arch=x64 --dist-url=https://atom.io/download/atom-shell`

Package it up for distribution:

`electron-packager ./ p5.serialcontrol --version=1.4.1`