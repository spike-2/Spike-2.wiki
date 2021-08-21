This plugin allows admins and bot experts to draft announcements, get approval, and send announcements without cluttering up #announcements with non-embed messages. Any actions from non-admins and non-bot experts will result in a permissions error.

## Create an announcement

Send a message with the following format: `$announce title ; content`

Spike will then delete your invocation message and reply with an embed. Your title will be prepended with `Admin Announcement: ` to allow for reaction processing. Spike will then react with a series of reactions for approval or cancellation of an announcement.

## Approving/Cancelling an announcement

+ To approve an announcement, react with ☑️. The creator of an announcement cannot approve it.
+ To cancel an announcement, react with ❌. Only the creator of an announcement can cancel it.

## Sending an announcement

Once the required number of approvals have been reached, Spike will react with 📫. Any admin or bot expert can react with 📫 to immediately send the announcement in #announcements. The content will be prepended with `@everyone\n` so users get notified. A receipt will be replied to the reacted message as well.

## View pending announcements

In case pending announcements get lost in a sea of messages, send `$pendingannouncements` to get direct links to any pending announcements.