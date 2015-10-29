Welcome to the restcomm-sdk-dotnet wiki!

Accounts:
Object properties of restcomm.Account:
    AuthToken
    DateCreated
    DateUpdated
    FriendlyName
    Sid
    Status
    Uri

GetAccountInfo() - Complete, in testing. Example below.
>             string AccountSid = "ACae6e420f425248d6a26948c17a9e2acf";
>             string AuthToken = "{Your Auth Token}";
>             string IpAddr = "10.0.0.230";
>             string Port = "8080";
>             RestCommRestClient restcomm = new RestCommRestClient(AccountSid, AuthToken, IpAddr, Port);

>             Account acct = restcomGetAccountInfo(AccountSid);

CreateSubAccount() - Complete, in testing. Example below.
>             string AccountSid = "ACae6e420f425248d6a26948c17a9e2acf";
>             string AuthToken = "{Your Auth Token}";
>             string IpAddr = "10.0.0.230";
>             string Port = "8080";
>             RestCommRestClient restcomm = new RestCommRestClient(AccountSid, AuthToken, IpAddr, Port);

>             Account acct = restcomm.CreateSubAccount("FriendlyName",
>                 "email@yahoo.com", "password");

ListSubAccounts()

DeleteSubAccount()

ChangeAccountPassword()