## `buildfire.components.drawer`

The `drawer` component provides a contextual modal that slides up from the bottom of the app. It will appear above any plugins, along with a backdrop that will dismiss the modal.

This component supports multiple tabs, which can be populated with either fully custom markup, or a list of actions.

# How to use the Drawer Component
The `drawer` component supports the following method.

## `openBottomDrawer(options, callback)`
This method takes an `options` object and builds the drawer UI. The `callback` will be executed with information on actions taken by the user.

### `options`
  * `header`
    * String, optional
    * This can be text or stringified HTML
    * Renders as a header for the drawer
  * `richContent`
    * String, optional.
    * This can be text or stringified HTML
    * Renders as the body of the drawer
    * If `richContent` is passed, overrides any `listItems` or `tabs`
  * `listItems`
    * Array, optional
    * Renders as the body of the drawer
    * When an item is clicked, the callback executes with that item's data
  * `tabs`
    * Array, optional
    * Renders as the body of the drawer
    * Supports both `richContent` and `listItems`
 
#### How to use `listItems`
`listItems` is an array of actions presented to the user. Each item has the following structure:
* `item`
  * `id`
    * String, required
    * Unique ID to differentiate actions taken by the user
  * `text`
    * String, required
    * Text presented to the user
  * `icon`
    * String, optional
    * Icon that renders alongside the item

When an action is clicked, its data is passed to the callback.

#### How to use `tabs`
`tabs` is an array of tab data used to render multiple tabs in the drawer. Tabs can either be `richContent` or `listItems`. Both options act identically to their counterparts above. 

