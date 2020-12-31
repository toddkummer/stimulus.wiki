This fork of [Stimulus](https://github.com/hotwired/stimulus) introduces the ability to connect controllers with a parent child relationship. It mimics the declarative style of targets, classes, and values.

If a controller has children, then it declares them with a static property:

`static children = ['item', 'messageBox']`

If a controller has a parent, then it  declares it with a static property:

`static children = 'ListOfItems'`
