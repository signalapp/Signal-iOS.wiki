## Building 

Take a look at [BUILDING.md](https://github.com/WhisperSystems/Signal-iOS/blob/master/BUILDING.md) for the rundown on building the project.

## Registering a testing account

Most features will require you to register a Signal account. **Do not re-register your existing Signal phone number** as this will invalidate your existing account. 

Instead, you will need to get a phone number you can use for testing. [Google Voice](https://www.google.com/voice/b/0) works great, as do other free phone providers. SMS is easiest, but you can also use a landline to verify via audio code.

## Testing interactions with other Signal users

From your testing account you can communicate with your regular Signal account. Just make sure your regular account number is in the contacts of your testing device (Simulator or otherwise).

## Known limitations 

Per Apple's security policy, you will not be able to receive push notifications on your development build. This means this means you will not be notified of incoming calls or messages if your phone is locked, or if Signal is not the foreground app.

You should be able to receive messages and place and receive calls if Signal is running in the foreground.