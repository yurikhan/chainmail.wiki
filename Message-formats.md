## Existing formats

Two message formats are in common use: `text/plain` and `text/html`.

### What’s wrong with plain text?

Most clients, when dealing with plain text mail, assume a screen capable of displaying 80 columns of text. They wrap at 72 to leave space for quoting. However, in this age of mobile devices 80 columns is not a viable assumption any more. And overflowing leads to ugly quoting and broken lines.

`text/plain` is “plain” only nominally. In fact, there is almost always some internal structure to it. Everybody who sends plain text mail uses `>` for quoting, and many also use `*emphasis*` and `* bulleted lists` and more.

Much of the plain text mail can be rendered as Markdown.

### What’s wrong with HTML?

`text/html`, as implemented in the majority of mail clients, is problematic. Mail clients that offer HTML mail authoring generally have no respect for semantic HTML and insist on stuffing presentation markup in `style` attributes. Messages from each sender uses different font faces, sizes and colors.

## Composition

The mail client should compose messages in Markdown and render them to semantic HTML5 with no presentation markup. It should send messages as `multipart/alternative`, the first part being the original `text/x-markdown` source and the second being the rendered `text/html` with no styling. Other HTML-capable clients will display the HTML part using the default stylesheet and the recipient’s preferred font; other text-only clients will display the markdown source as plain text which will still be legible.

## Display

The user should be able to select any of the alternatives and switch between them easily. The client should also keep a priority list of formats and use that to select an alternative by default.

`text/html` alternatives can be displayed as source (possibly syntax-highlighted), as is (with remote resources blocked by default but an option to fetch them), or filtered (with any obnoxious formatting removed).

`text/plain` and `text/x-markdown` formats can be displayed as source or rendered to HTML.

In all cases, a user-customizable stylesheet should be applied.

## Replying and forwarding

If the original message contains a `text/x-markdown` alternative with a supported flavor, it shall be used as the original message source. Otherwise, if there is a `text/html` alternative, it shall be transformed into markdown. Otherwise, the plain text alternative shall be used.

When replying, a single level of quoting shall be applied to the original source.