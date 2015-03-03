## How are my text messages encrypted?

Signal uses [Curve25519](https://en.wikipedia.org/wiki/Curve25519), [AES-256](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard) and [HMAC-SHA256](https://en.wikipedia.org/wiki/Hash-based_message_authentication_code) when handling messages. The security of these algorithms has been tested over many years of use in hundreds of different applications. Messages sent via Signal are [end-to-end encrypted](https://en.wikipedia.org/wiki/End-to-end_encryption), which means that they can only be read by you and your intended recipients.

The [Axolotl](https://github.com/trevp/axolotl/wiki) ratchet in Signal is the most advanced cryptographic ratchet available. Axolotl ensures that new AES keys are used for every single message, and it provides Signal with both [forward secrecy and future secrecy](https://www.whispersystems.org/blog/advanced-ratcheting/) properties. Signal's protocol suite also features [enhanced deniability properties](https://whispersystems.org/blog/simplifying-otr-deniability/) that improve on those provided by [OTR](https://otr.cypherpunks.ca/), except unlike OTR all of these features work well in an [asynchronous mobile environment](https://whispersystems.org/blog/asynchronous-security/).

We believe that the Axolotl and TextSecure protocols in Signal represent the current state of the art in secure messaging. 

## How are my voice calls encrypted?

Signal uses the [RedPhone protocol](https://github.com/WhisperSystems/RedPhone/wiki/Encryption-Protocols), which is based on [ZRTP](http://en.wikipedia.org/wiki/ZRTP) and [SRTP](http://en.wikipedia.org/wiki/Secure_Real-time_Transport_Protocol). The impenetrable strength of ZRTP and the RedPhone protocol were both specifically cited in [internal NSA documents](http://www.spiegel.de/international/germany/inside-the-nsa-s-war-on-internet-security-a-1010361.html) as being "catastrophic" to their surveillance efforts.

## Can Open Whisper Systems see my text messages or listen to my phone calls?

Absolutely not, and no one else can either. Everything in Signal is always end-to-end encrypted. There are no exceptions.

## Can I verify my contact’s key?

Yes. You can tap and hold on a contact's name in the conversation view to see advanced identity verification options. Support for automatic verification using scanned QR codes is available in this section, and full fingerprints are also displayed for manual verification purposes.

Additionally, Signal provides a shortcut to quickly copy your fingerprint so that it can be included in an email, message, or Tweet. Simply go to the Privacy section in the Settings menu and tap on the fingerprint to add it to your clipboard.

![Key Verification UI](http://cl.ly/ZtQQ/en-US-iPhone6Plus-10-FingerprintView-portrait.png)

## Who sees what?

Phone calls, messages, and attachments are only visible to you and the other people with whom you are communicating.

## What about metadata?

* Because your phone will be connecting to Signal's servers, your cellular carrier can determine whether or not you are using the service. However, your carrier cannot gather any information about the individuals or groups with whom you are communicating.
* Apple's push notification service can theoretically gather metadata about when you are receiving phone calls and messages, but Apple does not have access to any information about their origin or contents.
* Remember, anyone who has your number in their address book can see whether or not you have signed up for the service. You can register using any valid phone number. Please keep this in mind if using encrypted communications has the potential to get you in trouble. You can read more about the state of private contact discovery [here](https://whispersystems.org/blog/contact-discovery/).

## Are group chats encrypted?

Yes. Group conversations are encrypted too. An in-depth explanation of this process is available on [our blog](https://whispersystems.org/blog/private-groups/).

## Is the data on my device encrypted too?

While no messaging solution can keep you perfectly safe in the event of a full device compromise, Signal has been engineered to be highly resistant to direct physical attacks:

* If you have a passcode on your iPhone (and you should!), all Signal files will be encrypted by the operating system.
* Signal files are completely excluded from iCloud and iTunes backups.
* A second layer of encryption is used for the message database (outside of attachments). The key for this database is stored in the iPhone's hardware keychain. This defense mechanism is useful against an attacker that has filesystem access but is unable to root the device.

## Are there any plans to support iOS 7?

No, unfortunately that's not possible. Signal uses APIs that were first introduced in iOS 8 and that are not available in earlier releases. Furthermore, iOS 7 is no longer being supported by Apple at all, and it contains several serious security vulnerabilities. Users are encouraged to upgrade to the latest version of iOS, if possible.

## I don't get an SMS verification code, what should I do?

We take verification issues seriously and we are doing our best to make sure Signal works well no matter where you live. Please let us know on the [wiki](https://github.com/WhisperSystems/Signal-iOS/wiki/SMS-Verification-problems---Network-issues) so that we can investigate.