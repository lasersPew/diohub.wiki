# Installation
<a href="https://play.google.com/store/apps/details?id=com.felix.diohub"><img src="https://user-images.githubusercontent.com/33877135/129138668-8d48aaf5-c844-4e38-bb9b-78df12af8ea9.png" width="300"></a>


or

[Download the latest apk here](https://github.com/NamanShergill/diohub/releases)


# Build from source:

- [Install Flutter on your system.](https://flutter.dev/docs/get-started/install)
- [Create a GitHub OAuth application.](https://docs.github.com/en/developers/apps/building-oauth-apps/creating-an-oauth-app)
- Create a file under `lib\app` named `keys.dart` with the following content:
    ```dart
  class PrivateKeys {
  static const clientID = '<ClientID of the app from the previous step>';
  static const clientSecret = '<ClientSecret of the app from the previous step>';
  }
  ```
- Run `flutter pub get` and build the project.
