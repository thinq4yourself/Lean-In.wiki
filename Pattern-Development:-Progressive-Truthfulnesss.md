## Progressive Truthfulnesss
> [Progressive truthfulness] is perhaps a better way to build models of physical objects...Start with a model that is fully detailed but only resembles what is wanted. Then, one adjusts one attribute after another, bringing the result ever closer to the mental vision of the new creation, or to the real properties of a real-world object

> ...Starting with exemplars that themselves have consistency of style ensures that such consistency is the designer's to lose.

> ~ Frederick Brooks - [The Design of Design](http://www.amazon.com/gp/product/0201362988/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=0201362988&linkCode=as2&tag=seui-20&linkId=IUAKN3YQ7NNJ6IQ2)


Components in a UI framework are designed to help developers adhere to [progressive truthfulness](https://books.google.com/books?id=0qG4TQi-e-4C&pg=PT234&lpg=PT234&dq=%22progressive+truthfulness%22+frederick+brooks&source=bl&ots=yrjNc6wnz8&sig=PJoYODuRku2A1kBoFOPfn4iGYnc&hl=en&sa=X&ved=0CCIQ6AEwAGoVChMImdSMpIOVxgIVCx-sCh3EQgBu#v=onepage&q=%22progressive%20truthfulness%22%20frederick%20brooks&f=false) in their development. If you want to know what this is, look an UI application that was hand built, using no patterns, and try to scale it in less than 2 weeks.

Instead of having to create components from a blank canvas, developers using a solid UI framework only need to specify how their components should differ from the default theme using [CSS variables](http://lesscss.org/features/#variables-feature).

## Lead by Example
### Sitewide Defaults
Any UI library worth its weight in salt will includes a default set of named colors. Components with color variations inherit these global variables when defining how colors should appear.

Each level of inheritance includes a special file `site.variables` which defines theme-wide defaults that each component can extend.

Global variables use higher level abstractions, to avoid tedium in having to modify multiple properties to change the appearance of an element.

Other button shades like those used in `hover`, `active` and `focus` states are created by modifying the saturation and lightness of color variabless, these derived variables will automatically adjust to our new color palette.

```
@primaryColor   : @pink;
@secondaryColor : @grey;
@red            : #B03060;
@orange         : #FE9A76;
@yellow         : #FFD700;
@olive          : #32CD32;
@green          : #016936;
@teal           : #008080;
@blue           : #0E6EB8;
@violet         : #EE82EE;
@purple         : #B413EC;
@pink           : #FF1493;
@brown          : #A52A2A;
@grey           : #A0A0A0;
@black          : #000000;
```

### Component Defaults
Components inherit default values from these `site.variables` which they may redefine specifically for their component.

For example, you could decide that instead of the boring default grey checkboxes, you want ours to include the StudioConnect (or Target) branded colors. This can be accomplished in just a half-dozen variables.

For example: `site/modules/checkbox.variables`

```
/* Checkbox */
@checkboxActiveBackground: @primaryColor;
@checkboxActiveBorderColor: @primaryColor;
@checkboxActiveCheckColor: @white;
/* Focused Checkbox */
@checkboxActiveFocusBackground: @primaryColorFocus;
@checkboxActiveFocusBorderColor: @primaryColorFocus;
@checkboxActiveFocusCheckColor: @white;
@checkboxTransition: none;
/* Radio */
@radioActiveBackground: @white;
@radioActiveBorderColor: @primaryColor;
@radioActiveBulletColor: @primaryColor;
/* Focused Radio */
@radioActiveFocusBackground: @white;
@radioActiveFocusBorderColor: @primaryColorFocus;
@radioActiveFocusBulletColor: @primaryColorFocus;
/* Slider */
@sliderOnLineColor: @primaryColor;
/* Focused Slider */
@sliderOnFocusLineColor: @primaryColorFocus;
```

## Cascading Inheritance Pattern

### Theme Inheritance
When you build with **Themes** instead of custom coded styles, Themes can contain three separate levels of variable inheritance for easy development and onboarding of new developers.

Each level of inheritance corresponds to a different level of permanence for a variable.

1. Defaults: UI Defaults
2. Packaged Theme: Distributable Package (across other systems)
3. App Theme: App Specific Changes

Without this inheritance, we have no way distributing the theme across different systems that our users will come into contact with...unless we custom code and maintain each separate system's own CSS app theme (anti pattern).

#### Default Theme
A default theme provides baseline variables for a component (and components).

The best way to understand what variables are available for inclusion in a theme is to examine a component's default .variables file.

#### Packaged Theme
Packaged themes are themes bundled together in a folder for distribution into other systems. These can be maintained in their own repositories or simply carried between projects.

Packaged themes can be used by modifying values in our theme.config file.

#### Site Theme
A site theme is a special local-only theme that can be loaded on top of all other themes.

This is the best location to store changes that will be used on a single app, site or set of screens. A theme can be thought of as similar to a child theme in Wordpress.

Site theme files are optional includes and can be safely removed if you do not need to add additional changes to a component. However, site themes are ideal for maintaining customization at the end point, be it for a Wordpress site, Mailchimp template, or the main application built in Angular.

### Component Library
In order to build an application with an experience that helps the user be successful, instead of forcing them into our own design style and breaking the rules of Don't Make Me Think design, we use components to replicate common user interactions in our apps. Here is a short list of components that should be included in our UI library and themes:

- Accordion
- Checkbox
- Dimmer
- Dropdown
- Embed
- Modal
- Nag
- Popup
- Progress Rating
- Search
- Shape
- Sidebar
- Sticky
- Tab
- Transition
- more coming soon