The conventional Internet mail quoting style is to prefix quoted text with `>`, reply below the quote, interleave quotes and replies, and not quote more than necessary. In particular, quoting boilerplate is a big no-no.

The UI to that has been pretty much the same over the years: The user clicks “Reply”, the MUA presents a new message with all of the parent message pre-quoted and the cursor at the top, in the expectation that the user then goes down through the quote, removing all the unnecessary parts and adding replies.

However, people are lazy and uneducated, and they interpreted that as an invitation to write the reply above the quote and retain the whole quoted parent message.

In a corporate environment, many MUAs don’t even add the quote prefix. Instead, a large From/To/Sent/Subject block is put before the parent message text. Arguably, this makes it possible to add a new participant to a conversation.

I have been such a “new participant” many times, and I invariably curse when this happens. Because messages are ordered last-to-first, you have to start at the bottom, scan up until the start of the first message, then read down, then scan up two messagefuls, then read down, and so on ad nauseam.

There has to be a better way.

I have argued that the better way is to never discuss anything substantial in email, preferring web-based forums and wikis and what have you. I have suggested that mail lists must have web-accessible archives to which said new participants could be referred for context. But those are supersystem solutions; there has to be a solution within the boundaries of email.

First, one can easily notice that the From/To/Sent/Subject block very much resembles the header block of an RFC 822 message. The parent message wants to be not a fragment of a `text/plain` or a `text/html` message, but a `message/rfc822` body part in its own right. If this small change is made, the message with its parent and ancestors gains structure which makes it easier to present in a readable order.

* `multipart/mixed`
  * `text/plain` new content
  * `message/rfc822` parent
    * `multipart/mixed`
      * `text/plain` parent’s new content
      * `message/rfc822` grandparent
        * `text/plain` grandparent’s original message

Oh, but it looks like a containment tree degenerating into a linear structure. That’s a hint.

There is a standard message syntax for a collection of `message/rfc822` parts. It’s called `multipart/digest` and used by some mailing lists to send several messages in one, typically daily.

* `multipart/mixed`
  * `text/plain` new content
  * `multipart/digest`
    * `message/rfc822` parent
      * `text/plain` only their new text
    * `message/rfc822` grandparent
      * `text/plain` their original message

One more caveat: To cut down on excessive repetition, the digest SHOULD only be included when the reply’s set of recipients (`To`, `Cc` and `Bcc`) contains addresses not included in the parent’s set of recipients (`To` and `Cc`).

The MUA SHOULD detect the addition of a new participant and offer to add the digest. The digest CAN include the whole thread tree or only ancestors, and SHOULD be ordered chronologically and topologically.

Additionally, it should be possible to mark several messages in a mailbox and forward them as a digest. This opens a new message window so that the sender can add an explanatory note.