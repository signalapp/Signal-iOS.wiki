## Building 

Take a look at [BUILDING.md](https://github.com/WhisperSystems/Signal-iOS/blob/master/BUILDING.md) for the rundown on building the project.

## Registering a testing account

Most features will require you to register a Signal account. **Do not re-register your existing Signal phone number** as this will invalidate your existing account. Instead, get a number you can use for testing. e.g. via Google Voice or some other free provider. SMS is easiest, but you can also use a landline to verify via audio code.

## Testing interactions with other Signal users

From your testing account you can communicate with your regular Signal account. Just make sure your regular account number is in the contacts of your testing device (Simulator or otherwise).

## Known limitations 

Per Apple's security policy, you will not be able to receive push notifications on your development build. This means these features won't work:

- Cannot receive notifications while phone is locked or app is backgrounded
- Cannot receive incoming calls (outgoing calls should work)

