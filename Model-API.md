There are 2 ways to operate with Eml/VCard/iCalendar files available in Aspose.Email Cloud.
### Property sets
First is operating files as property sets. For example, to create iCalendar file using property set ([CreateCalendarAsync](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#CreateCalendarAsync)):

```csharp
var fileName = $"{Guid.NewGuid().ToString()}.ics";
startDate = startDate ?? DateTime.UtcNow.Date.AddDays(1).AddHours(12);
var endDate = startDate.Value.AddHours(1);
var request = new CreateCalendarRequest(fileName,
    new HierarchicalObjectRequest(
        new HierarchicalObject("CALENDAR", null,
            new List<BaseObject>
            {
                new PrimitiveObject("LOCATION", null, "location"),
                new PrimitiveObject("STARTDATE", null, startDate.Value.ToString("u")),
                new PrimitiveObject("ENDDATE", null, endDate.ToString("u")),
                new HierarchicalObject("ORGANIZER", null,
                    new List<BaseObject>
                    {
                        new PrimitiveObject("ADDRESS", null, "organizer@aspose.com"),
                        new PrimitiveObject("DISPLAYNAME", null, "Piu Man")
                    }),
                new HierarchicalObject("ATTENDEES", null,
                    new List<BaseObject>
                    {
                        new IndexedHierarchicalObject("ATTENDEE", null, 0,
                            new List<BaseObject>
                            {
                                new PrimitiveObject("ADDRESS", null, "attendee@aspose.com"),
                                new PrimitiveObject("DISPLAYNAME", null,
                                    "Attendee Name")
                            })
                    })
            }), new StorageFolderLocation(StorageName, folder)));
await emailApi.CreateCalendarAsync(request);
```
### Model API
And second way is **Model API**, where files are represented using models.

#### Operate iCalendar using Model API
iCalendar Model API supports:
- Get iCalendar file from Storage as CalendarDto ([GetCalendarModel](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#GetCalendarModel))
- Save CalendarDto to file on Storage ([SaveCalendarModel](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#SaveCalendarModel))
- Get list of iCalendar files from Storage folder ([GetCalendarModelList](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#GetCalendarModelList))
- Get iCalendar file from Storage as AlternateView ([GetCalendarModelAsAlternate](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#GetCalendarModelAsAlternate))
- Convert CalendarDto to AlternateView ([ConvertCalendarModelToAlternate](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#ConvertCalendarModelToAlternate))

See examples below:
First, we can create [**CalendarDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/CalendarDto.md) object:

```csharp
var calendar = new CalendarDto
{
    Attendees = new List<MailAddress>
    {
        new MailAddress("Attendee Name", "attendee@aspose.com", "Accepted")
    },
    Description = "Some description",
    Summary = "Some summary",
    Organizer = new MailAddress("Organizer Name", "organizer@aspose.com", null),
    StartDate = DateTime.UtcNow.AddDays(1).AddHours(12),
    EndDate = DateTime.UtcNow.AddDays(1).AddHours(13),
    Location = "Some location"
};
```
This model could be saved as an .ics file:
```csharp
var calendarFileName = $"{Guid.NewGuid()}.ics";
var folderLocation = new StorageFolderLocation(StorageName, folder);
await emailApi.SaveCalendarModelAsync(
    new SaveCalendarModelRequest(calendarFileName, new StorageModelRqOfCalendarDto(
        calendar, folderLocation)));
```
Or converted to an [**AlternateView**](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/AlternateView.md):
```csharp
var alternate = await emailApi.ConvertCalendarModelToAlternateAsync(
    new ConvertCalendarModelToAlternateRequest(
        new CalendarDtoAlternateRq(calendar, "Create", null)));
```
This AlternateView can be added to [**EmailDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailDto.md) object, which is also a part of Model API:
#### Operate Email using Model API
Email Model API supports:
- Get email document (EML/MHT/MSG/HTML) from storage as EmailDto ([GetEmailModel](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#GetEmailModel))
- Save EmailDto to file on storage, using one of supported formats ([SaveEmailModel](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#SaveEmailModel))
- Get list of email documents from Storage folder ([GetEmailModelList](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#GetEmailModelList))
- Send email using built-in client ([SendEmailModel](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#SendEmailModel))
- Add an email to specified folder in email account ([AppendEmailModelMessage](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#AppendEmailModelMessage))
- Fetch message from email account ([FetchEmailModel](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#FetchEmailModel))
- Get messages from email account folder ([ListEmailModels](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#ListEmailModels))

Create [**EmailDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailDto.md) object with [**AlternateView**](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/AlternateView.md) from previous example:
```csharp
var email = new EmailDto
{
    AlternateViews = new List<AlternateView> {alternate},
    From = new MailAddress("From address", "organizer@aspose.com", "Accepted"),
    To = new List<MailAddress> {new MailAddress("To address", "attendee@aspose.com", null)},
    Subject = "Some subject",
    Body = "Some body"
};
```
The email variable now represents an email message with iCalendar in it. This email can be saved to an .eml file:
```csharp
var emailFile = $"{Guid.NewGuid().ToString()}.eml";
await emailApi.SaveEmailModelAsync(
    new SaveEmailModelRequest("Eml", emailFile,
        new StorageModelRqOfEmailDto(email,
            folderLocation)));
```
Also, the email can be sent to `attendee@aspose.com` using built-in email client:
```csharp
//First, if there is no email client account configuration on storage:
//Create an IMAP account
var imapFile = $"{Guid.NewGuid().ToString()}.account";
var imap = new SaveMailAccountRequest(
    new SaveEmailAccountRequest(
        "imap.aspose.com", 993, "organizer@aspose.com", "Auto", "IMAP", "IMAP account",
        new StorageFileLocation(StorageName, folder, imapFile), "OrganizerPassword"));
await emailApi.SaveMailAccountAsync(imap);
//Create a SMTP account
var smtpFile = $"{Guid.NewGuid().ToString()}.account";
var smtp = new SaveMailAccountRequest(
    new SaveEmailAccountRequest(
        "smtp.aspose.com", 465, "organizer@aspose.com", "Auto", "SMTP", "SMTP account",
        new StorageFileLocation(StorageName, folder, smtpFile), "OrganizerPassword"));
await emailApi.SaveMailAccountAsync(smtp);

//Then, send the email
await emailApi.SendEmailModelAsync(
    new SendEmailModelRequest(
        new SendEmailModelRq(
            imapFile,
            smtpFile,
            new StorageFolderLocation(StorageName, folder),
            email)));
```

#### Operate VCard using Model API
VCard Model API supports:
- Get VCard file from storage as [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/ContactDto.md) ([GetContactModel](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#GetContactModel))
- Save [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/ContactDto.md) to Storage ([SaveContactModel](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#SaveContactModel))
- Get list of VCard files from Storage folder ([GetContactModelList](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#GetContactModelList))
- Recognize VCard from image to [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/ContactDto.md) ([AiBcrParseModel](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#AiBcrParseModel))

Create [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/ContactDto.md):
```csharp
var contact = new ContactDto
{
    Gender = "Male",
    Surname = "Thomas",
    GivenName = "Alex",
    EmailAddresses = new List<EmailAddress>
    {
        new EmailAddress
        {
            Category = new EnumWithCustomOfEmailAddressCategory("Work", null),
            Address = "alex.thomas@work.com",
            Preferred = true,
            DisplayName = "Alex Thomas"
        }
    },
    PhoneNumbers = new List<PhoneNumber>
    {
        new PhoneNumber
        {
            Category = new EnumWithCustomOfPhoneNumberCategory("Work", null),
            Number = "+49211424721",
            Preferred = true
        }
    }
};
```
Here `EnumWithCustom` is an enumeration with the custom value support. It has 2 fields: `Value` and `Description`. `Description` field is used only if `Value` is `"Custom"`. For example, if you want to create a phone number with the category `"For friends"`:

```csharp
number.Category = new EnumWithCustomOfPhoneNumberCategory("Custom", "For friends");
```

To save [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/ContactDto.md) to the storage:

```csharp
var contactFile = $"{Guid.NewGuid().ToString()}.vcf";
await emailApi.SaveContactModelAsync(
    new SaveContactModelRequest(
        "VCard", contactFile,
        new StorageModelRqOfContactDto(contact,
            new StorageFolderLocation(StorageName, folder))));
```

To parse an image to [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/ContactDto.md):
```csharp
var bytes = File.ReadAllBytes(imageFilePath);
var imageBase64 = Convert.ToBase64String(bytes);
var result = await emailApi.AiBcrParseModelAsync(
    new AiBcrParseModelRequest(
        new AiBcrBase64Rq(
            null,
            new List<AiBcrBase64Image>
            {
                new AiBcrBase64Image(true, imageBase64)
            })));
ContactDto firstVCard = result.Value.First();
System.Console.WriteLine(firstVCard.DisplayName);
```