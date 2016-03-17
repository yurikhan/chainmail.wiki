The standard threading mechanism is the `In-Reply-To` header field. When you reply to a message, the parent message’s `Message-ID` becomes the reply’s `In-Reply-To`.

There is also the `Subject` field. The message subject is its description for the message list and pretty much the sole criterion at which you will look when you need to find it.

Not everyone uses subjects and threading correctly. People start a new subthread without zeroing out `In-Reply-To`. People write useless subjects. People reply in a way that breaks threading.

It should be possible to detach a message from its parent thread and have it and its replies displayed as a separate thread. Conversely, it should possible to (re)attach a message to a new parent. It should be possible to edit a message’s subject.

These overrides should not modify the original messages (is this even possible on an IMAP server?) but instead be stored as specially formatted messages, possibly in a special folder on the server. (This ensures they are synchronized between clients.)