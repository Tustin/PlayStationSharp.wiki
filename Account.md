## Account
As mentioned previously on the [Authentication](https://github.com/Tustin/psn-csharp/wiki/Authentication) page, the Account class contains methods and properties specific to the current logged in user.

### Properties
`````csharp
public OAuthTokens AccountTokens { get; set; }
`````
Instance of the [OAuthTokens](https://github.com/Tustin/psn-csharp/wiki/OAuthTokens) class that contains the Authorization and Refresh tokens for the current account.

`````csharp
public Profile Profile { get; protected set; }
`````
Instance of the [Profile](https://github.com/Tustin/psn-csharp/wiki/Profile) class that contains details for the logged in account such as onlineId, trophy levels, avatar, etc.


### Constructor(s)
`````csharp
public Account(OAuthTokens tokens)
`````
Accepts an OAuthTokens object with the account's tokens. This gets stored in `AccountTokens`.


### Methods
````csharp
public async Task<bool> AddFriend(string psn, string requestMessage = "")
````
Adds the psn passed to the method, with an optional message to be sent with the request. This is an alernative to User.AddFriend.

````csharp
public async Task<bool> RemoveFriend(string psn) 
````
Removes the psn passed to the method from the currently logged in user's account. The user must be added already, otherwise the method will throw an exception.

````csharp
public async Task<List<User>> GetFriends(string filter = "online", int limit = 36)
````
Grabs all the friends added to the currently logged in user's account and returns a List of User objects. Accepts an optional `filter` parameter to sort which friends to grab and a `limit` parameter to limit how many friends get returned.