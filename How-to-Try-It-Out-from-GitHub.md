While this fork is not packaged, it is possible to try it out directly from GitHub.

First, add the fork as a project dependency:

`yarn add toddkummer/stimulus#parent-child-controllers --dev`

Then add the following script to your `package.json` file:
```json
  "scripts": {
    "stimulus-build": "cd node_modules/stimulus-repo && yarn install && yarn build"
  }
```

It is a bit of a manually step, and appears to need to be re-run each time a `yarn install` runs, but it does allow the fork to be tried out.

Finally, all of the Stimulus import statements must be updated to point to the resulting build:
`import { Controller } from 'stimulus-repo/packages/stimulus'