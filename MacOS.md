### Clear cache
```
watchman watch-del-all
rm -rf $TMPDIR/react-native-packager-cache-*
rm -rf $TMPDIR/metro-bundler-cache-*
rm -rf node_modules/
npm cache clean --force
```

### Install node-modules
```
yarn install
```

### Launch project
```
yarn start --reset-cache
```

### Set up Android environment
1. Install Android Studio
2. Run the code below
```
source ~/.bash_profile // Activate Android environment
adb devices // Check if Android environment is activated
```

### Set up iOS environment
1. Go to "emarshal-native/ios" path
2. Run the code below
```
pod install
```

### Find Android emulators
```
adb devices
```

### Run default Android emulator
```
ENVFILE=.env.production npm run android
```

### Run specific Android emulator
If you want run specific emulator, you need to launch the emulator from Android Studio first before run the command `ENVFILE=.env.production npm run android`.

### Find iOS emulators
```
xcrun simctl list devices
```

### Run iOS default emulator
```
ENVFILE=.env.production npm run ios
```

### Run specific iOS emulator
If you want run specific emulator, you need to launch the emulator from Xcode first before run the command `ENVFILE=.env.production npm run ios`.

### Enable Fast Refresh 
1. ctrl + M on the emulator
2. select "Enable Fast Refresh"

### Some errors below:
#### Find and kill process locking port on Mac
```
lsof -i :8081
kill -9 <PID>
```

#### stream-browserify could not be found within the project
```
npm install stream-browserify
```

#### filter-obj could not be found within the project
```
npm install filter-obj
```

#### Cannot find module 'error-stack-parser'
```
npm install error-stack-parser
```