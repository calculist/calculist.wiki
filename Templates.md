Templates are used to quickly generate a common set of items. To create a template, simply add items under an item with the text "templates". For example, if we have a list that looks like
```
My List
  templates
    days of the week
      Monday
      Tuesday
      Wednesday
      Thursday
      Friday
      Saturday
      Sunday
  This week
```
`days of the week` is a template that can be used to add the days of the week to other items using the `template` command. So, if we select the item `This week` and execute the command
```
template "days of the week"
```
The resulting list will look like
```
My List
  templates
    days of the week
      Monday
      Tuesday
      Wednesday
      Thursday
      Friday
      Saturday
      Sunday
  This week
    Monday
    Tuesday
    Wednesday
    Thursday
    Friday
    Saturday
    Sunday
```

It is helpful to add keyboard shortcuts for templates that are used frequently. Continuing with our example list, let's add a shortcut `alt + w` for the `days of the week` template.
```
My List
  keyboard shortcuts
    alt + w
      template "days of the week"
  templates
    days of the week
      Monday
      Tuesday
      Wednesday
      Thursday
      Friday
      Saturday
      Sunday
  This week
    Monday
    Tuesday
    Wednesday
    Thursday
    Friday
    Saturday
    Sunday
```
Now we can add the template simply by pressing `alt + w`.

Like keyboard shortcuts, templates can be defined globally in your [preferences](https://github.com/calculist/calculist/wiki/Configuring-Preferences) list, or locally within a given list.
