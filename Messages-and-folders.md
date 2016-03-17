Most mail messages have a `Message-ID` header field. That should be used as the message identity. Several message with the same `Message-ID`, possibly in different folders, possibly with different `Received` headers, are still conceptually a single message. There is no reason to ever show two copies of the same message in the message list.

Folders constitute a filing system for messages. A user may do the filing manually or with [[processing rules]].

When the user creates a new message, if possible, it should automatically gain any attributes that would cause it to be processed into the currently selected folder. Example: If the user files all messages addressed to a particular mailing list into a particular folder, creating a message with that folder selected shall automatically address the new message to that list.

If there is no rule that sorts into the current folder, the new message shall be somehow marked to be filed in the current folder anyway.

The `Sent` folder is a broken metaphor and shall not be used. Replies and forwards shall be filed with their parent messages by default. New messages, by default, shall be filed in the folder that was current at time of composition. In any case, messages can be moved or copied afterwards.