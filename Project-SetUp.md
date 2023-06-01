## Database
For the database, because our app is offline first we use [isar.dev](https://isar.dev/).
And because we want users to synchronize data we use [db.yegobox.com](https://db.yegobox.com/_) and [pocketbase.io](https://pocketbase.io/). (Ask YEGOBOX CTO to provide the credentials to log in to the system)

## Development of a new feature policy
- The developer should fork and clone the project.
- Every fix, feature, and chore is developed on a new branch.
- Changes are pushed to the developer fork’s branch, and a pull request is sent to the yegobox/flipper main branch.
- The pull request can be drafted, especially when the work is still in progress. Because we need daily progress pushed, you might need to convert your PR to a draft. [Changing the stage of a pull request - GitHub Docs](https://docs.github.com/en/pull-requests/about-pull-requests#changing-the-stage-of-a-pull-request)
- Every code should have unit testing, and GitHub Actions should run it.
- At the end of feature development, integration testing should be in place and passing on GitHub Actions.
- Upon successful merge, a new app should be pushed to the Google Play internal channel (this is done automatically).

## Setting up the project locally after forking the flipper repository
You can also follow the recording [here](https://www.loom.com/share/f4d2cb6cc584433fafe06f99d63e7bc6).
1. Run the following commands inside the project folder:
    ```shell
    git submodule update --init --recursive --remote
    ./git.sh (run this inside the project folder make sure you are using git bash terminal and this has executable permission)
    start ms-settings:developers
    dart pub global activate melos 2.9.0
    melos clean
    melos bootstrap
    start ms-settings:developers
    ```
2. Copy files — YEGOBOX CTO will guide you on this. These files will be missing in the project:
   - Android\app\google-services.json (you need to generate it yourself on the Firebase project to which you have been invited)
   - firebase_options missing file put the bellow content
```dart
import 'package:firebase_core/firebase_core.dart';

const firebaseOptions = FirebaseOptions(
  apiKey: "AIzaSyAGoZ8VfG0hplz66_pNCXutlgeMpkAVhQs",
  authDomain: "demoapp-912ed.firebaseapp.com",
  projectId: "demoapp-912ed",
  storageBucket: "demoapp-912ed.appspot.com",
  messagingSenderId: "455580464649",
  appId: "1:455580464649:web:a06de8f65706243ad6ead8"
);
```
- for missing config.dart
```dart
const GOOGLE_CLIENT_ID =
    'id.apps.googleusercontent.com';
const GOOGLE_REDIRECT_URI =
    'https://projectID.firebaseapp.com/__/auth/handler';
const TWITTER_API_KEY = 'key not neccessary';
const TWITTER_API_SECRET_KEY =
    'key not neccessary';
const TWITTER_REDIRECT_URI = 'ffire://';
const FACEBOOK_CLIENT_ID = 'key not neccessary';
```
3. Run `melos bootstrap`.
4. Update `web/index.html`.
5. On Microsoft publishing, we use yegobox@outlook.com. Password can be shared or an account can be added instead of the core password. [Microsoft Partner Center](https://partner.microsoft.com/en-us/dashboard/apps-and-games/overview).
6. Google Play is fully automated by GitHub Actions, so there is no need to share credentials.

## Best practices
- Ensure the package used is cross-platform. If not, make sure it has an abstraction so it does not break other platforms (see service modules for examples).
- Use the `flutter_driver` package for automated testing. This allows you to write automated tests for your app and run them on real devices or on the emulator.
- Follow the Flutter style guide when writing your code. This helps ensure that your code is consistent and easy to read.
- Use the `flutter analyze` command to check your code for any issues. This will help you catch any potential problems before running your app.
- Use widget testing to test individual widgets in isolation. This allows you to focus on testing a specific part of your app and makes finding and fixing any issues easier.
- Use dependency injection to make your code more modular and easier to test. This allows you to easily swap out different implementations of a dependency for testing purposes.
- Keep your widgets small and focused on a single task. This makes your code easier to read and maintain.
- Use async/await for asynchronous code and try/catch for error handling. This helps make your code more readable and easier to understand.
- Use the `dartfmt` tool to automatically format your code. This helps ensure that your code is consistently formatted and easier to read.
- Use the `pubspec.yaml` file to manage dependencies for your project. This makes it easy to update and manage the libraries your project depends on.
- Regularly run the `flutter clean` command to clear old build files and ensure that your app is built from scratch. This can help fix issues with outdated files or caches.

Links:
- [Flutter Installation Guide for Windows](https://docs.flutter.dev/get-started/install/windows)
- PocketBase backup: `pb_data/data.db`. If you are making a backup while the application is running, make sure to also copy the `-wal` and `-shm` files.
- You can also check the [PocketBase documentation](https://pocketbase.io/docs/going-to-production/#backup-and-restore).

# Windows Set Up
- Download the visual studio community edition here [visualstudio](https://visualstudio.microsoft.com/downloads/)
# Windows visual studio build tools
<img width="960" alt="image" src="https://github.com/yegobox/flipper/assets/8529700/cb220ae4-8f68-4c56-8c8f-562b632b07e9">
# Make sure these are installed
<img width="960" alt="image" src="https://github.com/yegobox/flipper/assets/8529700/5f6067c8-1d6f-427f-89f7-385376d4051c">

