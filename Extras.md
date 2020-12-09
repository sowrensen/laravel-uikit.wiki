**Laravel UIKit** provides a few extra styles for buttons and backgrounds. By default there are no success and warning buttons in UIKit. Also no success, warning, or danger background. This package added those styles out of the box since they are pretty common and widely used. The backgrounds can be used for various purposes. Here some custom badges are created using them.

![Extra Styles](assets/buttons-and-backgrounds.png)

## Customizaton

If you want to change the colors, set the following variables in `_variables.scss`:

```scss
$global-success-background: #32d296;
$global-warning-background: #faa05a;
$global-danger-background:  #f0506e;
```