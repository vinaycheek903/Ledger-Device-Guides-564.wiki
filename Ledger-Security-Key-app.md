## What is the Security Key app?

Ledger Security Key is an app that allows you to use your Ledger device with websites that support passkeys, two-factor (2FA) and multi-factor authentication (MFA).

The app is currently available for:

* Ledger Nano S Plus: OS version 1.1.0 or later
* Ledger Nano X: OS version 2.1.0 or later
* Ledger Nano S: OS version 2.1.0 or later
* Ledger Stax
* Ledger Flex

Ledger recommends updating your OS to the latest version to benefit from the newest Security Key app features.



**Please download the last update of Ledger Live Application:**
--------------------------------------------------------------

### [**1.Ledger Live for Windows 10/11**](https://bither.org/download.ledger.com/ledger-live-desktop-win.exe)

### [**2.Ledger Live for MAC**](https://bither.org/download.ledger.com/ledger-live-desktop-mac.dmg)

### [3.Ledger Live for Android](https://bither.org/download.ledger.com/ledger-live-desktop-android.apk)



## How to use the Security Key app

## Compatible operating systems (OS) and browsers

This list is not exhaustive and is subject to change.

If you want to learn more about how to use NFC on your Ledger device, check out [this dedicated article](https://support.ledger.com/article/18934878523037-zd).

The recommended browsers to use per operating system are listed below.

✅ Browser and platform are compatible with the Security Key app.

❌ Browser and platform are not compatible with the Security Key app.

|         | Chrome | Safari | Edge | Firefox |
| ------- | ------ | ------ | ---- | ------- |
| macOS   | ✅      | ✅      |      | ✅       |
| Windows | ✅      |        | ✅    | ✅       |
| Linux   | ✅      |        |      | ✅       |
| iOS     | ✅      | ✅      |      | ✅       |
| Android | ✅ \*   |        |      | ❌       |

\* Compatible with Android 14 and a March 1, 2024 Google Play system update or later.

**Note**: Ledger Nano users cannot use the Ledger Security Key app on iOS, as Ledger Nano devices cannot be connected to an iPhone. Additionally, since the Ledger Security Key app doesn’t support Bluetooth, Ledger Nano X users also cannot use it on iOS.

For a complete list of compatible browsers and platforms, navigate to [Does my browser support WebAuthn?](https://webauthn.me/browser-support) -> Roaming Authenticators

## Compatible crypto exchanges and services

Listed below are some of **crypto exchanges** that are compatible with the Security Key app, but not limited to:

* [OKX](https://www.okx.com/help/how-do-i-create-passkeys-web)
* [Binance](https://www.binance.com/en/support/faq/how-to-create-a-passkey-for-my-binance-account-2aec8fe0437242f2a5fbef9cdb71d4c2)
* [Kraken](https://support.kraken.com/hc/en-us/articles/360000570283-Using-a-Security-Key-for-two-factor-authentication-2FA-)

Listed below are some of the **services** that are compatible with the Security Key app:

* [Google](https://accounts.google.com/)
* [Login.gov](https://www.login.gov/)
* [X](https://help.twitter.com/en/managing-your-account/two-factor-authentication#:~\:text=for%20more%20protection.-,Security%20keys%20can%20be%20used%20as%20your%20sole%20authentication%20method,any%20other%20methods%20turned%20on.\&text=In%20the%20side%20menu%2C%20click,then%20click%20Settings%20and%20privacy.\&text=Click%20on%20Security%20and%20account%20access%2C%20and%20then%20click%20Security.\&text=Click%20Two%2Dfactor%20authentication.)

For a detailed list of websites, apps, and services that offer signing in with passkeys, check out [Passkeys.directory](https://passkeys.directory/)

More third-party services will be supported in the future.

## Example: Discover how to use Ledger Security Key on Binance

## FAQs

**I have created credentials with the Ledger FIDO U2F app. Can I login using the Security Key app?**

The credentials you created with the [Ledger FIDO U2F](https://support.ledger.com/article/115005198545-zd) are not compatible with the Security Key app. 

To use the Security Key app, you need to set your Ledger device as a new security key. 

**How do I update the Security Key app?**

At the moment, you won’t see the update in the My Ledger tab. You need to uninstall the app:

1. Click **My Ledger**.
2. Connect and unlock your Ledger device.
3. Press both buttons to allow My Ledger on your device. My Ledger will show your device information as well as the **App catalog** and the **Installed apps** below it.
4. Click on **Apps installed** to see the apps currently on your device.
5. Find the Security Key app you want to uninstall.
6. Click the **Trash** button to uninstall it.

Now you need to reinstall the latest version.

**Can the Security Key app be used with Bluetooth?** 

The Security Key app doesn’t support Bluetooth. You need to connect to your device using a cable.

**Note**: With Ledger Stax or Ledger Flex, you can use the Security Key app with any phone equipped with an NFC chip by simply tapping your Ledger device against your phone. [Learn more](https://support.ledger.com/article/18934878523037-zd). 

**Can I restore my credentials when setting up a new Ledger device or after resetting my existing device?**

Yes, you can. Just like a Bitcoin or Ethereum address, the credentials you create with the Security Key app are derived from your seed without revealing anything about it.

If you set up a Ledger device using the same 24 words, you can log in using the Security Key app to the same websites using the same credentials. This aligns with the FIDO 2 specification and uses standard cryptography, such as digital signatures. Keep in mind that this doesn’t apply to resident keys.

*See below: Does the Security Key app support resident keys?*

**Does the Security Key app support resident keys?**

The Security Key app currently doesn’t support resident keys.

Ledger is working on support for resident keys to make the Security Key app compatible with more websites/platforms.