## Plain text

* `Content-Type: text/plain`

### …with attachments

* `Content-Type: mutipart/mixed`
  * `Content-Type: text/plain`
  * `Content-Type:` _whatever_  
    `Content-Disposition: attachment`
  * …

## HTML with plain text fallback

* `Content-Type: multipart/alternative`
  * `Content-Type: text/plain`
  * `Content-Type: text/html`

### …and presentation elements

* `Content-Type: multipart/alternative`
  * `Content-Type: text/plain`
  * `Content-Type: mulitpart/related`
    * `Content-Type: text/html`  
      with body referring to `cid:` URIs
    * `Content-Type: image/`_whatever_  
      `Content-Disposition: inline` or `attachment`  
      `Content-Id:` _whatever_

### …and attachments

* `Content-Type: multipart/mixed`
  * `Content-Type: multipart/alternative`
    * `Content-Type: text/plain`
    * `Content-Type: text/html`
  * `Content-Type:` _whatever_  
    `Content-Disposition: attachment`

## HTML-only

* `Content-Type: text/html`

### …with presentation elements

* `Content-Type: multipart/related`
  * `Content-Type: text/html`
  * `Content-Type: image/`_whatever_  
    `Content-Disposition: inline` or `attachment`  
    `Content-Id:` _whatever_

### …with attachments

* `Content-Type: multipart/mixed`
  * `Content-Type: text/html`
  * `Content-Type:` _whatever_  
    `Content-Disposition: attachment`
  * …

### …with presentation elements and attachments

* `Content-Type: multipart/mixed`
  * `Content-Type: multipart/related`
    * `Content-Type: text/html`
    * `Content-Type:` _whatever_  
      `Content-Disposition: inline` or `attachment`
    * …
  * `Content-Type:` _whatever_  
    `Content-Disposition: attachment`
  * …

## Calendar notifications

* `Content-Type: multipart/alternative`
  * `Content-Type: text/html`, often empty
  * `Content-Type: text/calendar; method=REQUEST` or `CANCEL`

### …and replies

* `Content-Type: text/calendar; method=REPLY`

* `Content-Type: multipart/mixed`
  * `Content-Type: multipart/alternative`
    * `Content-Type: text/plain`
    * `Content-Type: text/calendar; method=REPLY`
  * `Content-Type: application/ics`  
    `Content-Disposition: attachment`

## Quirks

### ATTxxxxx.html

The `multipart/mixed` type represents an ordered sequence of parts [RFC 2046]. Their presentation is specified by the `Content-Disposition` header field [RFC 2183]: if `inline`, the part should be displayed automatically; if `attachment`, after explicit user request; if absent, at the MUA discretion.

In particular, this permits sequences where an attachment is followed by an inline or unspecified part. It follows that such parts are to be displayed.

Apple Mail is known to originate such messages.

Microsoft Exchange has a bug that causes all parts following the first attachment to also become attachments, named `ATT00001.htm` or `ATT00001.txt`, with sequentially increasing numbers. These should be treated as if `Content-Disposition` were absent.

### `multipart/digest`

A `multipart/digest` message is a container of several individual messages. The original intent was that MUAs would display such a container as a mailbox, allowing the user to interact with each message individually. Then something went horribly wrong…

Thunderbird seems to treat each message in a digest as an attachment. To read a nested message, the user has to open the attachment.

Apple Mail [did not support][1] digests as of 2008.

[1]: https://discussions.apple.com/thread/1651387

TODO: Subscribe to some list in digest mode and see how different clients handle it.