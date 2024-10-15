LSX refers to a Messaging system / protocol that is used for communication between games and your EA App client (formerly Origin).
It's typically ran over an encrypted TCP connection on port 3216, and uses XML to serialize Request, Response & Event packets.

Examples of usage are:
* Managing game trials
* Authenticating players
* Querying entitlements (DLC and unlocks) and user profiles
* Managing text & voice chats and lobbies

You can find out more about encryption and overall packet structure [here](https://github.com/zeroKilo/BF1SuckerWV/blob/master/BF1SuckerWV/LSX.cs)