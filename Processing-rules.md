Processing rules is a way to automatically file incoming messages into folders according to formal criteria.

In addition to usual conditions like “if header *such-and-such* contains value *this-and-that*”, there should be one more powerful criterion. Namely, the client should be able to look at the `In-Reply-To` and `References` header fields, find the messages referenced therein, and file replies with their (grand)*parents.

Sometimes people exchange several replies before adding you or one of your mailing lists to the `To` or `Cc`. Now you have a deeply quoted, top-posted piece of sheet that has to be read bottom-to-top. Perhaps there should be a way to heuristically reconstruct missing messages from that.