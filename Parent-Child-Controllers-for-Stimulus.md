# Parent-Child Controllers

This fork of [Stimulus](https://github.com/hotwired/stimulus) introduces the ability to connect controllers with a parent-child relationship. It mimics the declarative style of targets, classes, and values.

## Definitions

Define `parent` and `children` names in your controller using static properties. Only one parent can be defined per controller.

```JavaScript
// controllers/search_controller.js
import { Controller } from "stimulus"

export default class extends Controller {
  static children = [ 'searchResult' ]
  // …
}

// controllers/search_result_controller.js
import { Controller } from "stimulus"

export default class extends Controller {
  static parent = [ 'search' ]
  // …
}

```

## Properties

For each child name defined in the `static children` array, the following properties are added to your controller, where `[name]` corresponds to the child's name:

Kind | Name | Value
:-- | :-- | :--
Singuluar | this.[name]Child | The first matching child
Plural | this.[name]Children | An array of the children

The parent is available as `this.parent` regardless of the name specified.

## Naming Conventions

Always use camelCase to specify parent and child names, since they map directly to properties on your controller. The names must match the controller identifier of the related controller.

For example, if the child the SearchResultController, then the identifier of the controller in the html is `search-result` and the child name is `searchResult`.
