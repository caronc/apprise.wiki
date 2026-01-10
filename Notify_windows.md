<!-- APPRISEIT_MIGRATION_BANNER_START -->
> [!IMPORTANT]
> **Documentation Moved**: This Wiki is archived and no longer maintained.
>
> :point_right: Please view the official documentation at **[AppriseIt.com](https://appriseit.com)** for the latest content.
---
<!-- APPRISEIT_MIGRATION_BANNER_END -->

## Microsoft Windows Notifications
* **Source**: n/a
* **Icon Support**: Yes
* **Message Format**: Text
* **Message Limit**: 250 Characters per message

Display notifications right inside of your windows application.  This only works if you're sending the notification to the same windows system you're currently accessing.  Hence this notification can not be sent from one PC to another.

You may have to install a dependency on your windows system to get this to work.  Simply run:
```bash
# windows:// minimum requirements
pip install pywin32
```

### Syntax
There are currently no options you can specify for this kind of notification, so it's really easy to reference:
* **windows**://

### Parameter Breakdown
| Variable    | Required | Description
| ----------- | -------- | -----------
| duration    | No      | Optionally set the duration of the popup message in seconds. By default this value is set to `12`

#### Example
Assuming we're on a Windows computer, we can send a Windows Notification to ourselves:
```bash
# Send ourselves a windows notification
apprise -vv -t "Test Message Title" -b "Test Message Body" \
   "windows://"
```

Here is an example where we shorten the duration the popup stays active for:
```bash
# Send ourselves a windows notification
apprise -vv -b "A 5 second popup" "windows://?duration=5"
```