Aspose.Email Cloud supports different Email message file formats:
- EML
- MSG
- MHTML
- HTML

Email message file can be downloaded from the Storage in any of these formats (use [GetEmailAsFile](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#GetEmailAsFile)):
```csharp
Stream file = await emailApi.GetEmailAsFileAsync(
    new GetEmailAsFileRequest(
        "file.eml", //File name on the Storage
        "Msg",  //desired format
        "First Storage",    //The Storage name
        "folder/on/storage" //File location on the Storage
    ));
```

To convert an email message file from disk to desired format, use [ConvertEmail](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#ConvertEmail):
```csharp
Stream convertedFile = await emailApi.ConvertEmailAsync(
    new ConvertEmailRequest("Msg", File.OpenRead("file/on/disk")));
```