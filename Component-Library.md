## Running it locally

The component library is generated as part of the `./server.sh dev` task, or by running `npm start` from the project root.

## Viewing the component library locally
You can view the Component Library locally by going to [http://localhost:9032/component-library/](http://localhost:9032/component-library/)

## Adding a component

### Comment Syntax

Each component should have one documentation block describing the component's various states.

Add a multiline comment above the component you wish to document. Each block consists of two required parts and a few optional parts:

* A heading (required)
* A description of what the style does or looks like (optional)
* An example of the markup inline (optional)
* A list of modifier classes or pseudo-classes and how they modify the style (optional)
* A reference to the style's position in the style guide (required)

### Example:
```
/*
Buttons

A standard button suitable for clicking. Also, *markdown* works.

Markup:
<div class="button {{modifier_class}}">Button text</div>

:hover   - Highlights when hovering.
.button--primary - Indicates button is the primary action.

Styleguide Buttons
*/

.button {
  &:hover {
    ...
  }
}

.button--primary {
  ...
}
```

See the [kss-node](https://github.com/kss-node/kss/blob/spec/SPEC.md#style-documentation) documentation on documentation formatting

## Templates

The template that the output is generated from lives in the [component-library-template](https://github.com/hmrc/component-library-template/) repo.

This template is included in this project as a dependency in `package.json`

## Deployment pipeline

The component library is generated and deployed to GitHub Pages as part of our ci job.
Every commit to master results in a new deployment.

## Viewing the component library

You can view the deployed component library on [http://hmrc.github.io/assets-frontend](http://hmrc.github.io/assets-frontend)

## Further Details

Details on further commands for the component library can be found in the [README](https://github.com/hmrc/assets-frontend/tree/component-library#component-library)