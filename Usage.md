The eIDReader uses UWP's backed-in [SmartCard APIs](https://docs.microsoft.com/en-us/windows/uwp/security/smart-cards).

The first thing you need to do is connect to the SmartCardReader you want to read from:

```c#
string selector = SmartCardReader.GetDeviceSelector();

DeviceInformationCollection smartCardReaders =
    await DeviceInformation.FindAllAsync(selector);

//For the sake of the demo, take the first one
var device = smartCardReaders.FirstOrDefault();

if (device == null)
    return;

SmartCardReader reader = await SmartCardReader.FromIdAsync(device.Id);

IReadOnlyList<SmartCard> cards = await reader.FindAllCardsAsync();

//For the sake of the demo, let's assume there is one card inserted.
var card = cards.FirstOrDefault();

if (card == null)
    return;

using (SmartCardConnection connection = await card.ConnectAsync())
{
    //
}

```
Once you have a SmartCardConnection, you can use the eIDReader ReadEIdData extension method to read the eID data from the card.

```c#
using (SmartCardConnection connection = await card.ConnectAsync())
{
    data = await connection.ReadEIdData();
}
```
The data that is being returned is a value tuple:
```c#
(Dictionary<byte, string> address, Dictionary<byte, string> identity)
```
The data (string) can be easily accessed by using the predefined Tags.
```c#
 (Dictionary<byte, string> address, Dictionary< byte, string> identity)? data = null;

 using (SmartCardConnection connection = await card.ConnectAsync())
 {
     data = await connection.ReadEIdData();
 }
 var identityData = data.Value.identity;
 var addressData = data.Value.address;

 FullName.Text = $"{identityData[Tags.ID_FIRST_NAME]} {identityData[Tags.ID_LAST_NAME]}";
 PlaceOfBirth.Text = identityData[Tags.ID_BIRTH_LOCATION];
```
The DateOfBirth also comes back as a string (the 'raw' string that is on the ID card). There is a helper method that can parse the raw string to a DateTime object:
```c#
var dateOfBirth = EIdDateHelper.GetDateTime(identityData[Tags.ID_BIRTH_DATE]);
```