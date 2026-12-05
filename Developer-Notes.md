# Developer notes
* The iNethi-toolkit-app is developed using Expo with React Native. (https://expo.dev/)
* To start developing / tweaking the app is quite easy.
* You will need a Linux machine like Ubuntu / Xubuntu 26.04 with terminal access.
* Install the following packages first:

```bash
sudo apt update
sudo apt install nodejs npm -y
```

***


## Expo Application Services (EAS)

* You also need to register as a developer on the Expo website. It is free.
* To interact with Expo Application Services (EAS) from your terminal, you must first install the [EAS CLI](https://docs.expo.dev/eas/cli/) globally.

```bash
sudo npm install -g eas-cli
```
* You then need to login on EAS. To do this issue the following from the terminal.

```bash
eas login
```
* This will launch a browser going the the Expo website:

<img width="957" height="455" alt="expo_login" src="https://github.com/user-attachments/assets/ecee0a18-3f6d-40d0-9623-13b4df6cbd53" />

* After you logged in you will get this message:

<img width="860" height="310" alt="expo_login_2" src="https://github.com/user-attachments/assets/6942b1bd-5858-4837-97da-b913234a173d" />

* You will also get a notification on the terminal where you launched the **eas login** command.

```bash
eas login
Waiting for browser login...
If your browser doesn't automatically open, visit this link to log in: https://expo.dev/login?client_id=eas-cli&redirect_uri=http://localhost:40869/auth/callback&response_type=code&code_challenge=BwpstVT1o8CHTGOIWyVd5xLAYkcD1e_VLR3L-vExXlI&code_challenge_method=S256&state=5lKmdJZXkqlgZEBfPth3s0zx-vd5IeFynEaj9wM3eD8&confirm_account=true
Logged in
```
> [!TIP]
> You can use the `eas whoami` command to see who you are logged in on the EAS server.


* Next we can checkout the iNethi-toolkit-app.


***

 ## Checkout iNethi-toolkit-app

* Checkout the latest git code:
```bash
git clone https://github.com/iNethi/iNethi-toolkit-app.git
#If you want / need to create a feature branch
git branch feature-yoco-payment
git checkout feature-yoco-payment
```

* Issue the following commands after the checkout

```bash
cd iNethi-toolkit-app/inethi
npm install
npx expo start -c
#This will launch the app for testing purposes
npx expo start -c
Starting project at /home/system/Documents/iNethi-toolkit-app/iNethi-toolkit-app/inethi
Starting Metro Bundler
warning: Bundler cache is empty, rebuilding (this may take a minute)
The following packages should be updated for best compatibility with the installed expo version:
  expo@53.0.22 - expected version: ~53.0.27
  expo-constants@17.1.7 - expected version: ~17.1.8
  expo-router@5.1.5 - expected version: ~5.1.11
  react-native@0.79.5 - expected version: 0.79.6
Your project may not work correctly until you install the expected versions of the packages.
▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄
█ ▄▄▄▄▄ █▀▀ ████ ▄█ ▄▄▄▄▄ █
█ █   █ █▄▀██▀██▀ █ █   █ █
█ █▄▄▄█ █ ▄ █  ▀ ██ █▄▄▄█ █
█▄▄▄▄▄▄▄█ █ ▀▄█ █▄█▄▄▄▄▄▄▄█
█  ▀▄▀▀▄ █▀█  ▄▀▄▄▀  ▄▀▄▄▀█
███ ▄  ▄▄ ▀▀  ▀ ▀█▄▀ ▀▀█▄▄█
█▄█▄█▄ ▄█▀▀▄ █  ▄▀█ ▄█ ██▀█
█▄▀▀▀▀ ▄▄ ▀▄ █▀██ ▄▄ ▀▀██▄█
█▄▄▄▄▄█▄█▀▄▄█ ▀▄  ▄▄▄ █ ▄ █
█ ▄▄▄▄▄ █▄▄▄▄ █▄  █▄█  ▀ ▄█
█ █   █ █▀▄▄▀▄▄▀▀▄ ▄▄ █▀▄██
█ █▄▄▄█ █▀▀███  █  █▄  ▄█▄█
█▄▄▄▄▄▄▄█▄█▄██▄▄█▄███▄▄█▄▄█

› Metro waiting on exp://192.168.8.101:8081
› Scan the QR code above with Expo Go (Android) or the Camera app (iOS)

› Web is waiting on http://localhost:8081

› Using Expo Go
› Press s │ switch to development build

› Press a │ open Android
› Press w │ open web

› Press j │ open debugger
› Press r │ reload app
› Press m │ toggle menu
› shift+m │ more tools
› Press o │ open project code in your editor

› Press ? │ show all commands

Logs for your project will appear below. Press Ctrl+C to exit.

```
> [!CAUTION]
> * There is an option on the screen that says `Press w │ open web`.
> * Please note that it will open a browser but things will not work in the browser since the web needs some additional packages.
> * You are advised to stick with Android for testing.

***


## Expo Go
* Expo Go is a very handy app that you install on an Android (or Apple) which helps you to test Expo apps.
* As you can see above the expo app generates a QR code which you can scan from the Expo Go app to launch a working copy of the mobile app on your phone.
* There is however one gotcha. This Mobile app was created using the Expo SDK53 and the current Expo Go is using SDK54.
* You thus have to manually download the Expo Go app that uses SDK53 (Instead of using the App store)
* Here is a link to Expo Go using SDK53: https://expo.dev/go?sdkVersion=53&platform=android&device=true 
* If all goes well you will see the following on your phone through the Expo Go app:

<img  height="400" alt="inethi_app" src="https://github.com/user-attachments/assets/a8e210bf-a5eb-44c0-b08c-b20abf10a08b" />


***

### Adjusting the server to connect to
* The iNethi-toolkit-app interacts with an iNethi toolkit Backend server.
* The default server URL it will connect to is: https://backend.inethicloud.net/api/v1
* If you want to change it simply create a `.env` file under **iNethi-toolkit-app/inethi** with the URL that should be used
 ```env
   EXPO_PUBLIC_BACKEND_URL=https://backend-dev.inethicloud.net/api/v1
   ```
* This will then be used by `lib/axiosInstance.ts`. Here is the code snippet from the file:

```typescript
// Get the backend URL from environment variable or use default
const BACKEND_URL = process.env.EXPO_PUBLIC_BACKEND_URL || 'https://backend.inethicloud.net/api/v1';

```

***

 ## Building the .apk package
* You will typically test the new features you added before the final package.
* If you want to create an installable package instead of using Expo Go, you can use the `eas` command to build a package.
* To do this you need to issue the following command
```bash
eas build -p android --profile preview --local
```
* The profile is one of the profiles in the `eas.json` file.
* Here is a sample of the file from the project:
```JavaScript
{
  "cli": {
    "version": ">= 16.18.0",
    "appVersionSource": "remote"
  },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal"
    },
    "production": {
      "autoIncrement": true
    }
  },
  "submit": {
    "production": {}
  }
}
````

* When you first issue the command, you should get an error similar to this one:

```bash
eas build -p android --profile preview --local
★ eas-cli@20.3.0 is now available.
To upgrade, run:
npm install -g eas-cli
Proceeding with outdated version.

You don't have the required permissions to perform this operation.

This can sometimes happen if you are logged in as incorrect user.
Run eas whoami to check the username you are logged in as.
Run eas login to change the account.

Original error message: Entity not authorized: AppEntity[c3b53fc1-6c1f-45a9-817a-b4540aeda863] (viewer = RegularUserViewerContext[43b76f41-cdd2-408c-96c5-73b26ec9e8d5], action = READ, ruleIndex = -1)
Request ID: 9213bd1e-fa6f-43f6-844d-e7f02839380d
    Error: GraphQL request failed.

```
* This error is because `eas` require each project to belong to someone and are identified by a project ID.
* You can however _take over_ the project by simply looking for the following inside the app.json file:
```JavaScript
"extra": {
      "router": {},
      "eas": {
        "projectId": "c3b53fc1-6c1f-45a9-817a-b4540aeda863"
      }
    }
```
* Remove it and try again.
```JavaScript
"extra": {
      "router": {}
    }

```
* It will now ask you to confirm to create an new Project ID.
* This will now mark the project as belonging to you.
* There after the package compilation will kick off.
* It is quite resource heavy and took ~ 1 hour on my machine to complete.
* If it is successful, you will see something like the following:
```bash
│ :react-native-edge-to-edge:processReleaseManifest                                     │       1.1s │     0.1% │ executed   │ ░░░░░░░░░░░░░░░░░░░░ │
│ :react-native-reanimated:configureCMakeRelWithDebInfo[arm64-v8a]                      │       1.0s │     0.1% │ executed   │ ░░░░░░░░░░░░░░░░░░░░ │
│ :react-native-screens:compileReleaseJavaWithJavac                                     │       1.0s │     0.1% │ executed   │ ░░░░░░░░░░░░░░░░░░░░ │
├───────────────────────────────────────────────────────────────────────────────────────┼────────────┼──────────┼────────────┼──────────────────────┤
│ TOTAL                                                                                 │    1113.2s │   100.0% │            │                      │
└───────────────────────────────────────────────────────────────────────────────────────┴────────────┴──────────┴────────────┴──────────────────────┘

[UPLOAD_APPLICATION_ARCHIVE] Application archives:
[UPLOAD_APPLICATION_ARCHIVE]   - /tmp/system/eas-build-local-nodejs/51ec88b2-7c2d-4abe-9cc0-0fd27982bb3d/build/inethi/android/app/build/outputs/apk/release/app-release.apk (101.8 MB)
[UPLOAD_APPLICATION_ARCHIVE] Uploading application archive...
[PREPARE_ARTIFACTS] Preparing artifacts
[PREPARE_ARTIFACTS] Writing artifacts to /home/system/Documents/iNethi-wip/iNethi-toolkit-app/inethi/build-1782061360587.apk
[SAVE_CACHE] Local builds do not support saving cache.

Build successful
You can find the build artifacts in /home/system/Documents/iNethi-wip/iNethi-toolkit-app/inethi/build-1782061360587.apk

``` 
* The package can be served from an HTTPS website with a valid FQDN and certificate in order for it to be installed on an Android phone.