This is an automated email configuration discovery API. It performs more than 5 different configuration discovery methods simultaneously to support the maximum count of email providers.
You can find an email server's configuration with these 3 different  methods:
### Discover without validation
The simplest way to discover email configuration is calling [DiscoverEmailConfig](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#discoveremailconfig) method:
```csharp
var configs = await emailApi.DiscoverEmailConfigAsync(
    new DiscoverEmailConfigRequest("example@gmail.com"));
```
This method performs email configuration discovery using all methods that do not require validation. All methods invoked in parallel and the best result is returned to the user.
`DiscoverEmailConfigRequest` contains one extra field - `fastProcessing`. This field determines that there is no need for the best possible result. If `fastProcessing` is set to `true`, service will also run all discover methods in parallel and return the first successful result without waiting for others:
```csharp
var configs = await emailApi.DiscoverEmailConfigAsync(
    new DiscoverEmailConfigRequest("example@gmail.com",
        fastProcessing:true));
```
`DiscoverEmailConfig` returns list of `EmailAccountConfig` objects. Use reference documentation to see list of available configuration fields: [EmailAccountConfig reference](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailAccountConfig.md)
`ExtraInfo` field contains extra information like OWA or EWS urls, enable protocol instructions, etc.
For example, to print IMAP configuration for Gmail to console:
```csharp
var imap = configs.Value
    .First(config => config.ProtocolType == "IMAP");
System.Console.WriteLine(imap.ToString());
```
This code will print text like:
```
class EmailAccountConfig {
  DisplayName: Google Mail
  ProtocolType: IMAP
  Host: imap.gmail.com
  Port: 993
  SocketType: SSLAuto
  AuthenticationTypes: System.Collections.Generic.List`1[System.String]
  ExtraInfo: System.Collections.Generic.List`1[Aspose.Email.Cloud.Sdk.Model.NameValuePair]
  IsValidated: False
}
```

### Discover with validation
To discover email configuration with validation, use methods [DiscoverEmailConfigOauth](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#discoveremailconfigoauth) and [DiscoverEmailConfigPassword](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#discoveremailconfigpassword).
These methods use all algorithms from `DiscoverEmailConfig` and some extra. Also, the discovered configuration will be validated, if it is possible. Service will try to connect to all discovered protocols using provided auth data.
#### Discover using password
To discover email configuration using password authentication use [DiscoverEmailConfigPassword](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#discoveremailconfigpassword) method:
```csharp
var configs = await emailApi.DiscoverEmailConfigPasswordAsync(
    new DiscoverEmailConfigPasswordRequest(
        new DiscoverEmailConfigPassword
        {
            Address = "example.login@gmail.com",
            Password = "example.password",
            FastProcessing = true
        }));
```
You can also provide `Login` if it is not same as `Address`.
#### Discover using OAuth 2.0
To discover email configuration using OAuth 2.0 use [DiscoverEmailConfigOauth](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#discoveremailconfigoauth) method:
```csharp
var configs = await emailApi.DiscoverEmailConfigOauthAsync(
    new DiscoverEmailConfigOauthRequest(
        new DiscoverEmailConfigOauth(
        {
            Address = "example.login@gmail.com",
            ClientId = "Your client id",
            ClientSecret = "Your client secret",
            RefreshToken = "Your refresh token",
            FastProcessing = true
        }));
```
You can provide `Login` if it is not same as `Address`. You can also provide `RequestUrl` (an URL to obtain an access token). For some servers `RequestUrl` is discovered automatically.