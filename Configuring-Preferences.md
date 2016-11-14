Your preferences list can be found at `app.calculist.io/username/preferences` (where `username` is your username).

This list contains three items:

- [`keyboard shortcuts`](https://github.com/calculist/calculist/wiki/Keyboard-Shortcuts)
- [`templates`](https://github.com/calculist/calculist/wiki/Templates)
- `onpageload`

The `keyboard shortcuts` defined here will apply globally across all of your lists, and `templates` defined here are available to use in all of your lists. The items under `onpageload` are commands that get executed whenever the page loads.

If you make changes to your preferences, you must refresh the page of any other open lists for those changes to take effect.

The default preferences are shown below. If you wish to reset your preferences to the defaults, first delete the items in the list, and then copy and paste the text below.

```
my preferences
  keyboard shortcuts
    ctrl + enter
      enter command mode
    alt + =
      add text "\[=]"
    alt + shift + ;
      add text "\[:]"
    alt + 0
      goto -1
    alt + spacebar
      goto ($parent)
    ctrl + spacebar
      toggle collapse
    ctrl + right
      zoom in
    ctrl + left
      zoom out
    ctrl + up
      collapse all
    ctrl + down
      expand all
    ctrl + alt + up
      collapse items recursively
    ctrl + shift + d
      duplicate
    ctrl + shift + delete
      delete
    ctrl + shift + down
      move down
    ctrl + shift + up
      move up
    ctrl + shift + right
      indent
    ctrl + shift + left
      outdent
    ctrl + shift + spacebar
      toggle collapse siblings
    alt + enter
      new item
    ctrl + k
      template "kanban"
    ctrl + w
      template "days of the week"
  templates
    kanban
      DONE
      IN PROGRESS
      TODO
    days of the week
      Monday
      Tuesday
      Wednesday
      Thursday
      Friday
      Saturday
      Sunday
  onpageload
    // remove the "//" to execute the commands when the page loads
    // hide header
    // change theme "dark"
      default theme is "light"
    // change font "Courier New"
      see fonts.google.com for other available fonts
```
