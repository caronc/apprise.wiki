<!-- APPRISEIT_MIGRATION_BANNER_START -->
> [!IMPORTANT]
> **Documentation Moved**: This Wiki is archived and no longer maintained.
>
> :point_right: Please view the official documentation at **[AppriseIt.com](https://appriseit.com)** for the latest content.
---
<!-- APPRISEIT_MIGRATION_BANNER_END -->

## Société Française du Radiotéléphone (SFR)
* **Source**: https://www.sfr.fr/
* **Icon Support**: No
* **Message Format**: Text
* **Message Limit**: 160 Characters per message

### Syntax
Valid syntax is as follows:
* `sfr://{user}:{password}@{space_id}/{PhoneNo}`
* `sfr://{user}:{password}@{space_id}/{PhoneNo1}/{PhoneNo2}/{PhoneNoN}`

### Parameter Breakdown
| Variable        | Required | Description
| --------------- | -------- | -----------
| user       | Yes      | The user associated with your SFR account.
| password   | Yes      | The password associated with your SFR account.
| space_id   | Yes      | The Space ID associated with your SFR account.
| PhoneNo         | **\*No**   |  The phone number you wish to notify
to | Yes | This is the Phone Number that will receive the notification; this is an alias of PhoneNo
lang | No (default value set) | This is required by SFR when sending an SMS. Default to `fr_FR`
from | no | This is the sender name that will be seen when people receive the sms. It *MUST* be registered previously in the SFR Business DMC Account
timeout | No | This is the time after which the SMS will be dropped by SFR. Default to `2880` minutes
voice | No | This is the voice used when SMS is encoded as a vocal. Not applicable in apprise, but must be set for API compatibility reasons. Default to `claire08s`.

#### Example
Send a SFR Notification:
```bash
# Assuming our {user} is foo
# Assuming our {password} is bar
# Assuming our {space_id} is 1234
# Assuming our {PhoneNo} - is in the US somewhere making our country code +1
#                        - identifies as 800-555-1223
apprise -vv -t "Test Message Title" -b "Test Message Body" \
   sfr://foo:bar@1234/18005551223

# the following would also have worked (spaces, brackets,
# dashes are accepted in a phone no field):
apprise -vv -t "Test Message Title" -b "Test Message Body" \
   sfr://foo:bar@1234//1-(800) 555-1223
```