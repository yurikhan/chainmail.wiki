Most existing mail clients display the list of messages in a folder in a treeview control, with replies grouped under the parent and indented one position. This is wrong.

No one ever calls a group of related messages a *tree*. Everyone says *thread*. A thread is a linear structure.

Not surprisingly, the average number of direct replies to a mail message is very close to one.

When you have a sufficiently lively thread, by the end of the third day you have a horizontal scrollbar spanning two screen widths, or you just don’t see the subject any more. (Not that it ever contains anything useful, but still!)

The right way to display replies is:

* The main case: Messages that constitute a thread without any branching should be displayed as a vertical list.
  * But only starting with the second one. The first message should have a control that folds the whole thread.
* Fallback: If a message has two or more replies, they shall be displayed as children. The main rule shall be applied to them recursively.

Additionally, if the subject of a reply is 90% similar to its parent, display the first significant line instead. (This will require recognizing and ignoring quotes and salutations.)