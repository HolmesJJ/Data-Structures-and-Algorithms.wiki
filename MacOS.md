### React Native environment setup
* https://reactnative.dev/docs/environment-setup

### Install softwares
* Android Studio
    * For macOS M1 user: https://stackoverflow.com/questions/64907154/android-studio-emulator-on-macos-with-arm-cpu-m1
        1. https://developer.android.com/studio/archive -> Android Studio Arctic Fox latest version -> Mac (Apple Silicon)
        2. Install arm64 emulator
* Xcode

### Install Homebrew
* https://brew.sh/
    * For macOS M1 user, after Homebrew is installed, need to add the following code to `vim ~/.zshrc`, then run `source ~/.zshrc` activate
```
path=('/opt/homebrew/bin' $path)
export PATH
```

### Check Homebrew
```
brew -v
```

### Install dependencies
```
brew install node
brew install watchman
brew install cocoapods
npm install -g yarn
```

### Check dependencies
```
node -v
watchman -v
pod --version
yarn -v
```

### Delete node modules
Delete file "<PROJECT_FILE_NAME>/node_modules"

### Clear cache
```
watchman watch-del-all
yarn cache clean
```

### Install node modules
```
yarn install
```

### Launch server
```
yarn start --reset-cache
```

### Set up Android environment
1. Install Android Studio
2. After Android Studio is installed, need to add the following code to `vim ~/.bash_profile`, then run `source ~/.bash_profile` activate
```
export ANDROID_HOME=/Users/<CHANGE_TO_YOUR_USERNAME>/Library/Android/sdk
export PATH=${PATH}:${ANDROID_HOME}/tools
export PATH=${PATH}:${ANDROID_HOME}/platform-tools
export PATH="$PATH:/opt/yarn-[version]/bin"
export PATH="$PATH:$(yarn global bin)"
```

### Set up iOS environment
1. Go to "<PROJECT_FILE_NAME>/ios" path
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

#### Some modules could not be found within the project
```
npm install stream-browserify
npm install filter-obj
npm install error-stack-parser
npm install @babel/helper-compilation-targets
npm install --save-dev babel-plugin-polyfill-corejs2
npm install --save-dev babel-plugin-polyfill-corejs3
npm install --save-dev babel-plugin-polyfill-regenerator
```