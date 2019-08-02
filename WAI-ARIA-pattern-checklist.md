# WAI-ARIA pattern checklist

## Keyboard Interaction

> For a vertically oriented tree:
>
> When a single-select tree receives focus:
>
> - [ ] If none of the nodes are selected before the tree receives focus, focus is set on the first node.
> - [ ] If a node is selected before the tree receives focus, focus is set on the selected node.
>
> When a multi-select tree receives focus:
>
> - [ ] If none of the nodes are selected before the tree receives focus, focus is set on the first node.
> - [ ] If one or more nodes are selected before the tree receives focus, focus is set on the first selected node.

The [examples](https://www.w3.org/TR/wai-aria-practices/#TreeView)  don't behave like this at the moment (?). Focus is set on the last element with focus before the tree dropped focus, or if it has never been interacted to, the first element. 
This is what we currently do.

<br/>
<br/>

> - Right arrow:
>
>   - [x]     When focus is on a closed node, opens the node; focus does not move.
>   - [x]     When focus is on a open node, moves focus to the first child node.
>   - [x]     When focus is on an end node, does nothing.
>
> - Left arrow:
>   - [x]     When focus is on an open node, closes the node.
>   - [x]     When focus is on a child node that is also either an end node or a closed node, moves focus to its parent node.
>   - [x]     When focus is on a root node that is also either an end node or a closed node, does nothing.
> - [x]     Down Arrow: Moves focus to the next node that is focusable without opening or closing a node.
> - [x]     Up Arrow: Moves focus to the previous node that is focusable without opening or closing a node.
> - [x]     Home: Moves focus to the first node in the tree without opening or closing a node.
> - [x]     End: Moves focus to the last node in the tree that is focusable without opening a node.
> - [x]     Enter: activates a node, i.e., performs its default action. For parent nodes, one possible default action is to open or close the node. In single-select trees where selection does not follow focus (see note below), the default action is typically to select the focused node.
> - [x]     Type-ahead is recommended for all trees, especially for trees with more than 7 root nodes:
> - [x]     Type a character: focus moves to the next node with a name that starts with the typed character.
> - [ ]     Type multiple characters in rapid succession: focus moves to the next node with a name that starts with the string of characters typed.
>
> - [x] \* (Optional): Expands all siblings that are at the same level as the current node.

### Selection in multi-select trees:

>   Recommended selection model -- holding a modifier key while moving focus is not necessary:
>
> - [x] Space: Toggles the selection state of the focused node.
> - [ ] Shift + Down Arrow (Optional): Moves focus to and toggles the selection state of the next node.
> - [ ] Shift + Up Arrow (Optional): Moves focus to and toggles the selection state of the previous node.
> - [ ] Shift + Space (Optional): Selects contiguous nodes from the most recently selected node to the current node.
> - [ ] Control + Shift + Home (Optional): Selects the node with focus and all nodes up to the first node. Optionally, moves focus to the first node.
> - [ ] Control + Shift + End (Optional): Selects the node with focus and all nodes down to the last node. Optionally, moves focus to the last node.
> - [ ] Control + A (Optional): Selects all nodes in the tree. Optionally, if all nodes are selected, it can also unselect all nodes.
>
> - [ ] In a single-select tree, moving focus may optionally unselect the previously selected node and select the newly focused node. This model of selection is known as "selection follows focus". Having selection follow focus can be very helpful in some circumstances and can severely degrade accessibility in others. For additional guidance, see Deciding When to Make Selection Automatically Follow Focus.
>
> - [ ] If selecting or unselecting all nodes is an important function, implementing separate controls for these actions, such as buttons for "Select All" and "Unselect All", significantly improves accessibility.
>
> - [ ] Horizontal trees.

## WAI-ARIA Roles, States, and Properties

> - [x] All tree nodes are contained in or owned by an element with role tree.
> - [x] Each element serving as a tree node has role treeitem.
> - [x] Each root node is contained in the element with role tree or referenced by an aria-owns property set on the tree element.
> - [x] Each parent node contains or owns an element with role group.
> - [x] Each child node is contained in or owned by an element with role group that is contained in or owned by the node that serves as the parent of that child.
> - [x] Each element with role treeitem that serves as a parent node has aria-expanded set to false when the node is in a closed state and set to true when the node is in an open state. End nodes do not have the aria-expanded attribute because, if they were to have it, they would be incorrectly described to assistive technologies as parent nodes.
> - [x] If the tree supports selection of more than one node, the element with role tree has aria-multiselectable set to true. Otherwise, aria-multiselectable is either set to false or the default value of false is implied.
> - [x] If the tree does not support multiple selection, aria-selected is set to true for the selected node and it is not present on any other node in the tree.
>       if the tree supports multiple selection:
> - [x] selected nodes have aria-selected set to true.
> - [x] All nodes that are selectable but not selected have aria-selected set to false.

> - [ ] If the tree contains nodes that are not selectable, those nodes do not have the aria-selected state.

Not applicable until nonselectable nodes are implemented.

<br/>
<br/>

> - [x]  The element with role tree has either a visible label referenced by aria-labelledby or a value specified for aria-label.

**Must be applied by the user of the library**.

<br/>
<br/>

> - [x] If the complete set of available nodes is not present in the DOM due to dynamic loading as the user moves focus in or scrolls the tree, each node has aria-level, aria-setsize, and aria-posinset specified.


> - [ ] If the tree element is horizontally oriented, it has aria-orientation set to horizontal. The default value of aria-orientation for a tree is vertical.

Not applicable until horizontal trees are implemented.
