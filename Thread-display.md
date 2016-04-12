Most existing mail clients display the list of messages in a folder in a treeview control, with replies grouped under the parent and indented one position. This is wrong.

No one ever calls a group of related messages a *tree*. Everyone says *thread*. A thread is a linear structure.

Not surprisingly, the average number of direct replies to a mail message is very close to one.

When you have a sufficiently lively thread, by the end of the third day you have a horizontal scrollbar spanning two screen widths, or you just don’t see the subject any more. (Not that it ever contains anything useful, but still!)

The right way to display replies is:

* The main case: Messages that constitute a thread without any branching should be displayed as a vertical list.
  * But only starting with the second one. The first message should have a control that folds the whole thread.
* Fallback: If a message has two or more replies, they shall be displayed as children. The main rule shall be applied to them recursively.

Additionally, if the subject of a reply is 90% similar to its parent, display the first significant line instead. (This will require recognizing and ignoring quotes and salutations.)

----

For use in a mail client, the algorithm must be formulated incrementally, in terms of message addition to and removal from an already populated folder.

## Add a message

At any given moment, the client knows of a subset of messages in the mailbox. The order it finds out about more messages is not defined strictly, because, in the interest of responsiveness, the client might first ask the server for the recent messages, then for unread messages, and finally for all the rest, roughly in reverse chronological order. The algorithm must be well-defined for all intermediate states, and must yield the same result for different ordering of the additions (i.e. be commutative).

In particular, a message may be missing within a branch. E.g. we have a message and its grandparent, but not the parent. In this case, the message must be linked directly under the grandparent, possibly along with its uncles.

1. Define the precedence relationship as follows: _A_ ≺ _B_ if `References` or `In-Reply-To` of _A_ contain the `Message-Id` of _B_. Observe that ≺ is a strict partial order.

2. Find the logical parent _P_ for the new message _N_.
    1. If _N_ has no `References` or `In-Reply-To` headers, or if these headers contain no message IDs that we know of, insert _N_ as a new root observing the sibling sorting order with respect to other roots and return.
    2. Otherwise, _P_ is the node corresponding to the last message ID in the concatenation of _N_’s `References` and `In-Reply-To` headers that we know of. Observe that _P_ ≺ _N_.

3. If _P_ has no child nodes and no following siblings, insert _N_ as _P_’s immediate following sibling and return.

4. If _P_ has no child nodes but has following siblings, consider the immediately following sibling _S_.
    1. If _P_ ≺ _N_ ≺ _S_, insert _N_ between _P_ and _S_ and return.
    2. Otherwise, if _P_ ≺ _S_ and _P_ ≺ _N_ but _N_ ⊀ _S_, then:
        1. Insert _N_ as a child of _P_.
        2. Demote _S_ to be another child of _P_, keeping the sibling sorting order wrt _N_.
        3. Demote all following sibling of _S_ to be children of _S_.
        4. Return.
    3. Otherwise _P_ ⊀ _S_ and they are true siblings. Insert _N_ as the only child of _P_ and return.

5. If _P_ has exactly one child node _C1_ or two or more nodes _C1_ ≺ _C2_ ≺ …:
    1. If _P_ ≺ _N_ ≺ _C1_, insert _N_ as _P_’s first child, immediately before _C1_, and return.
    2. Otherwise (_P_ ≺ _N_ and _P_ ≺ _C1_ but _N_ ⊀ _C1_):
        1. Demote all following siblings of _C1_ to be child nodes of _C1_, keeping their order.
        2. Insert _N_ as another child of _P_ observing the sibling sorting order wrt _C1_.
        3. Return.

6. Otherwise _P_ has multiple child nodes which are true siblings.
    1. Insert _N_ as a child node of _P_, keeping sibling order wrt child nodes of _P_.
    2. If there exists a child node _C_ of _P_ such that _P_ ≺ _N_ ≺ _C_, demote it to be _N_’s child.
    3. Return.

## Remove a message

1. If the message to be removed, _R_, has no child nodes, remove it and return.
2. If _R_ has an immediate preceding sibling _S_ and _S_ ≺ _R_, move _R_’s children to be _S_’s children, preserving sibling order, and return.
3. If _R_ has two or more child nodes _C1_ ≺ _C2_ ≺ …:
     1. Promote _C1_ to be a child of _R_’s parent _P_, keeping sibling order.
     2. Move _C2_ and its following siblings to be _C1_’s children.
     3. Return.
4. Otherwise, move _R_’s children to be _P_’s children, preserving sibling order, and return.