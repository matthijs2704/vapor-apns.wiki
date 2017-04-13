After you have the VaporAPNS instance, we can go ahead and create an notification payload.
There are multiple quick ways to create a push notification payload. Let's look at a few of them down below.

## 💡 Notification Types
### Body Only
The most simple notification just contains a body message:
```swift
let payload = Payload(message: "Your push message comes here")
```
![](https://github.com/matthijs2704/vapor-apns/raw/master/Images/Notifications/NotificationBodyOnly.png)

### Title and Body
```swift
let payload = Payload(title: "Title", body: "Your push message comes here")
```
![](https://github.com/matthijs2704/vapor-apns/raw/master/Images/Notifications/NotificationTitleBody.png)

### Hidden push notification
You can create a content-available push payload using:
```swift
let payload = Payload.contentAvailable
```

### Advanced notifications
If you want a more advanced way of creating a push payload, you can create the Payload yourself:
(This example creates a localized push notification with Jena and Frank as passed arguments)
```swift
let payload = Payload()
payload.bodyLocKey = "GAME_PLAY_REQUEST_FORMAT"
payload.bodyLocArgs = [ "Jenna", "Frank" ]
```
The possibilities are endless!