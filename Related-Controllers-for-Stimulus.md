This fork of [Stimulus](https://github.com/hotwired/stimulus) introduces the ability to connect related controllers. Nested controllers can establish a parent-child relationship, while non-nested controllers can be siblings. It mimics the declarative style of targets, classes, and values.

## Definitions

Define `parent`, `children`, and `siblings` names in your controller using static properties. Only one parent can be defined per controller.

```JavaScript
// controllers/search_controller.js
import { Controller } from "stimulus"

export default class extends Controller {
  static siblings = ['messageBox']
  static children = [ 'searchResult' ]
  // …
}

// controllers/search_result_controller.js
import { Controller } from "stimulus"

export default class extends Controller {
  static parent = 'search'
  // …
}

// controllers/message_box_controller.js
import { Controller } from "stimulus"

export default class extends Controller {
  static siblings = [ 'search' ]
  // …
}
```

## Properties

For each child name defined in the `static children` array, the following properties are added to your controller, where `[name]` corresponds to the child's name:

Kind | Name | Value
:-- | :-- | :--
Singular | this.[name]Child | The first matching child
Plural | this.[name]Children | An array of the children

For each sibling name defined in the `static siblings` array, the following properties are added to your controller, where `[name]` corresponds to the sibling's name:

Kind | Name | Value
:-- | :-- | :--
Singular | this.[name]Sibling | The first matching sibling
Plural | this.[name]Siblings | An array of the siblings

**Note:** The parent is available as `this.parent` regardless of the name specified.

## Naming Conventions

Always use camelCase to specify parent, child, and sibling names, since they map directly to properties on your controller. The names must match the controller identifier of the related controller.

For example, if the child the SearchResultController, then the identifier of the controller in the html is `search-result` and the child name is `searchResult`.


## Callbacks

Before and after callbacks are available for the registration of parent, child, and sibling controllers.

To perform logic when a child is registered with a parent controller, define either of the following methods on the parent, where `[name]` corresponds to the child's name:

- `before[name]ChildRegistration`
- `after[name]ChildRegistration`

To perform logic when a parent is registered with a child controller, define either of the following methods on the child:

- `beforeParentRegistration`
- `afterParentRegistration`

To perform logic when a sibling is registered with its sibling controller, define either of the following methods:

- `before[name]SiblingRegistration`
- `after[name]SiblingRegistration`

The callbacks receive the registered controller as the parameter.