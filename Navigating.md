Navigating a list is very similar to navigating a plain text document. The up and down arrow keys do what you would expect, and you can get around a list just fine using those two keys. However, Calculist also has some navigation features that can speed things up a bit.

`goto`
------

Let's start with the `goto` command. This command takes as input an item's guid, name, index, or the item object itself, and selects the given item. For example, by default, the keyboard shortcut `alt + spacebar` executes the command 
```
goto ( $parent )
```
which selects the parent item of the currently selected item. This makes it easy to quickly hop upwards in the hierarchy.

A good use case for the `goto` command is navigating to bookmarked items. One way to bookmark an item is to copy it's guid using the command
```
copy ( $guid )
```
, and pasting the guid in another item where you want to be able to find it. For example, in the list below, say `item A` and `item B` are far apart from each other, but you want to be able to navigate between them easily.

```
item A
... (many items)
item B
```

You could copy and paste the guids of each item to a sub-item of the other item. It might look something like this.

```
item A
  guid of item B [:] 70b75233-f46d-4956-ae0f-26c376b0a781
... (many items)
item B
  guid of item A [:] 36741d2e-a2a6-411f-9949-492032d8c8ad
```

Then, when you select the item `guid of item B` under `item A` and execute the command
```
goto ( $value )
```
you will be taken to `item B`, and likewise for `guid of item A`.

`alt + up/down`
---------------

The keyboard shortcuts `alt + up` and `alt + down` do not correspond to any command. When you hold down the `alt` key, navigating with the `up` and `down` keys becomes restricted to the current level of depth in the hierarchy. This makes it easy to skip over long sub-lists or parent items. For example, in the list below, if the currently selected item is `item A`, and you press `alt + down`, you would skip over the sub-items and go straight to `item B`.

```
item A
  sub-item 0
  sub-item 1
  sub-item 2
item B
```