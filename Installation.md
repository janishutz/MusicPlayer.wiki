To use MusicPlayer, you need to have an Apple Developer Account, or you need to get an Apple Developer Private Key & Tokens in some other way.

You can follow [Apple's official guide](https://developer.apple.com/help/account/configure-app-capabilities/create-a-media-identifier-and-private-key/) to create a Media Identifier. You need to select Apple Music API as the usage for it. Furthermore, you need your Apple Developer TeamID and the ID of the key you have just created. You can retrieve your TeamID on your Account page on the [Apple Developer Website](https://developer.apple.com/account). Enter the TeamID, your chosen StoreFront and your KeyID in the config file located in the config directory.

Then, run the app as you would do any other Node.js application.