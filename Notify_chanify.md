<!-- APPRISEIT_MIGRATION_BANNER_START -->
> [!IMPORTANT]
> **Documentation Moved**: This Wiki is archived and no longer maintained.
>
> :point_right: Please view the official documentation at **[AppriseIt.com](https://appriseit.com)** for the latest content.
---
<!-- APPRISEIT_MIGRATION_BANNER_END -->

## Chanify Notifications
* **Source**: https://chanify.net/
* **Icon Support**: No
* **Message Format**: Text
* **Message Limit**: 32768 Characters per message

### Syntax
Valid syntax is as follows:
* `chanify://{token}`

### Parameter Breakdown
| Variable        | Required | Description
| --------------- | -------- | -----------
| token         | **Yes**   | The token you generated as part of your Chanify account

#### Example
Send a notification to your Chanify account:
```bash
# Assuming our {token} is token
apprise -vv --body="Test Message" \
   "chanify://token"
```