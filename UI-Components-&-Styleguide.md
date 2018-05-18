# UI Components & Styleguide
A mini project, born out of necessity and perhaps, with a future. In any case, enough prologue, here's the deal...

> Well, KB came in mid-stream and everything looked to be so tickety inside that 'ol `mobile-frontend` we have and nothing insight said standardized but there was hope... for the work on a unified guide had begun. This process was helped by starting to use a more common UI language, a more semantic one. 

> Thus, the core of the components being configured and used are now branded to Groove's style guide, thanks to open source project React Semantic UI. 

> Now, to make this production quality some rework was surely in order so much was ripped apart and put back together to make more sense for our workflow and needs and constraints and stack requirements. This this document has begin to document the trail of what may one become a coherent set of docs that people have read and had once understood as useful.

---

## UI components
A robust set of UI components have been used to bootstrap KB in to the world. As it turns out, they are likely useful across all of Groove to some extent, especially after the style guide has been completed and the the components match that of any customized ones used solely for ticketing. 

### React components
- React UI components are code split into [`./src/ui.js`](#/blob/master/src/ui.js). 
- This is done via [`webpack.ui.js`](#/blob/kb/demo-prerelease/webpack.ui.config.js) via [`make ui_dll`](#/blob/kb/demo-prerelease/Makefile#L10) in the [Makefile](#/blob/kb/demo-prerelease/Makefile).

#### UI bundle
The components are bundled manually to ensure only used components are pulled into our bundle. 
The [current bundle](#/blob/master/src/ui.js) includes: 

```site, button, container, divider, header, icon, image, input, label, reveal, segment, form, grid, menu, card, feed, accordion, checkbox, dropdown, modal, popup, shape, sidebar, sticky, tab, api, form, state, visibility```

To add a new component, you would simply uncomment it from the following two files. Then rebuild with webpack so they are pulled into the ui bundle from the _node_modules_ source. 

Let's use `Breadcrumb` as an example - and pretend we want to use it now:

- In [`src/ui.js`](#/tree/master/src/ui.js#L24), uncomment `Breadcrumb` imports to bundle:

```
// Collections
require('semantic-ui-react/dist/es/collections/Breadcrumb')
require('semantic-ui-react/dist/es/collections/Breadcrumb/BreadcrumbDivider')
require('semantic-ui-react/dist/es/collections/Breadcrumb/BreadcrumbSection')
```

- In [`src/ui/components.js`](#/tree/master/src/ui/components.js#L27), uncomment `Breadcrumb` exports for use in the app:

```
// Collections
export { default as Breadcrumb } from 'semantic-ui-react/dist/es/collections/Breadcrumb'
export { default as BreadcrumbDivider } from 'semantic-ui-react/dist/es/collections/Breadcrumb/BreadcrumbDivider'
export { default as BreadcrumbSection } from 'semantic-ui-react/dist/es/collections/Breadcrumb/BreadcrumbSection'
```


### Importing UI components into your work
The components we then want to use in the app are imported using the new [`util/ui`](
#/tree/master/src/util/ui) utility. This is used to import the new `<Breadcrumb />` as explained above. The [`util/ui`](
#/tree/master/src/util/ui) utility loads in each component we use though [`util/ui/components`](#/blob/master/src/util/ui/components.js) as specified, based on what we have bundled (as explained above). We only import what has been bundled. ✔️ 

Here's how to use this using our `Breadcrumb` example from above:

#### Example
As mentioned Usage is straight forward and simple anywhere you want to use a component. To continue the example, let's add a Breadcrumb component to one of our views:

```
import React from 'react'
import { Breadcrumb, Segment } from 'util/ui'

const BadassBreadCrumb = (props) => (
  <Breadcrumb>
    <Breadcrumb.Section link>Home</Breadcrumb.Section>
    <Breadcrumb.Divider />
    <Breadcrumb.Section link>Playa Get Outa Here</Breadcrumb.Section>
    <Breadcrumb.Divider />
    <Breadcrumb.Section active>Take Me Back To {props.place}</Breadcrumb.Section>
  </Breadcrumb>
)

const MyExampleView = (props) => {
  return (
    <Segment basic>
      <BadassBreadCrumb place="Orion's Belt" />
    </Segment>
  )
}

export default MyExampleView

```

> For more examples on how to customize the component, check it out int he Groove Storybook: https://goo.gl/Fy8UzC

---

### Redux Components
Now that we have a full set of UI components, let's wrap them with love from Redux for our forms. Here, we're using 
redux-form on the input focused UI components. See Available Imports below for a full list.

Available imports:
- Checkbox
- Dropdown
- Input
- Radio
- TextArea

 All the fields are created through the `fieldEnhance` higher order component (HOC) which gives us the
 ability to extend and customize. `t` handles the `Form.Field` presentational logic which
 includes error reporting and a top `label`.

### Importing
It's super easy to import Redux fields. The only thing to remember is that when we import, we need to import from
a different place than the other, non-Redux form components. Here's an exmaple, not the import locations:

```
 import { Form, Button } from 'util/ui'
 import {
   Checkbox,
   Dropdown,
   fieldEnhance,
   Input,
   Radio,
   TextArea,
 } from 'util/ui/redux'
 ```


 #### Usage

 import { Field, reduxForm } from 'redux-form'
 import { Form } from 'util/ui'
 import { Checkbox, Dropdown } from 'util/ui/redux'

 const checkboxOptions = [{
  value: 'one', text: 'one', key: 'one',
 }, {
  value: 'two', text: 'two', key: 'two',
 }, {
  value: 'three', text: 'three', key: 'three',
 }];

 const TheAmazingThingIBuilt = (props) => {
 const { currentValue, handleSubmit, pristine, submitting } = props;
 return (
  <Form onSubmit={handleSubmit}>
    <Field
      component={Checkbox}
      currentValue={currentValue}
      name='The-Checkbox'
      placeholder='The Checkbox'
      required={true}
      topLabel='The Checkbox'
    />
    <Field
      component={Dropdown}
      currentValue={currentValue}
      name='The-Dropdown'
      options={checkboxOptions}
      placeholder='The Dropdown'
      required={true}
      topLabel='The Dropdown'
    />
  </Form>
 )
 }

 export default reduxForm({
 form: 'TheAmazingForm'
 })(TheAmazingThingIBuilt)

That's it. Everything else is already built, including reducers and selectors for the redux form you want to setup sand use. Then, you simply connect the form to the action(s) you want to make for data interactions (saves/loads). 

> Next up: Hydration is super simple with redux-form, but we need to initiate into the store and call the reducers from the pure components that are interacting with the redux-form. 

---

## Styleguide
Styles are still an evolving workflow, but essentially our [Storybook](#) app has a [Styleguide](#/tree/master/styleguide) app that makes things super flexible, like the React components. But, it's still a little disjointed since it's in such flux. 
Here's what we have now...

In the [Styleguide](#/blob/master/styleguide/Makefile#L16) app we have a simple make task that deploys latest built css and assets to our app here. CSS gets put at [`src/util/ui/ui.min.css`](#/blob/master/src/util/ui/ui.min.css) and is then import using webpack here:

> [webpack.config.js#L74](#/blob/master/webpack.config.js#L74)
```
const extractUICSS = new ExtractTextPlugin('code/ui.css')
plugins.push(extractUICSS)
```

Assets simply get put into the src/assets folders, fonts and images, respectively.

You can see [here](#/blob/master/webpack.config.js#L198) I've excluded UI code from the main styles build in webpack, and only included in it's own stream [here](#/blob/master/webpack.config.js#L221). 

---

## Styleguide Overview
All in all, the [Styleguide app](#/blob/master/styleguide) over in the [Storybook app](#) has a more complete set of [instructions](#/blob/master/styleguide/README.md) on how to update and build the style guide, but here's some features locally here in `mobile-frotnend`.


> Note: Overall the bundle size is now smaller and the style guide is smaller and more maintainable. Things are much cleaner and organized and faster to run, test, build, and deploy. The [`groove`](#/tree/master/styleguide/src/groove) style guide variables are configured on top of the ui component definitions, although there is a bit more to do with the range of updates to the Style Guide recently the architecture is now in place.

### Styleguide Imports
- Styleguide is deployed to [`util/ui.min.css`](#/blob/master/src/util/ui/ui.min.css) at about 418k :trollface: to keep with the rest of the ui code. 
- Styleguide is then `imported` in [`components/App/DesktopView/Layout/view.jsx`](#/blob/master/src/components/App/DesktopView/Layout/view.jsx) to work with the UI components. 
  - `import 'util/ui/ui.min.css'`
  - > This will move when we release it to Mobile as well as Desktop.
- Icons that are used are deployed to [`assets/icons/ui.eot`](#/blob/master/src/assets/icons/ui.eot), [`assets/icons/ui.svg`](#/blob/master/src/assets/icons/ui.svg), [`assets/icons/ui.ttf`](#/blob/master/src/assets/icons/ui.ttf), [`assets/icons/ui.woff`](#/blob/master/src/assets/icons/ui.woff), and [`assets/icons/ui.woff2`](#/blob/master/src/assets/icons/ui.woff2).
  - They are then imported from within [`src/util/ui.min.css`](#/blob/master/src/util/ui/ui.min.css)
