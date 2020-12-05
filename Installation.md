To install the package, run:

```shell
composer require sowrensen/laravel-uikit
```

Hence, run following command to install npm packages:

```shell
npm install uikit simplebar
```

In your `bootstrap.js` file, paste the following block of code:

```js
// Import simplebar
import 'simplebar'

// Import UIKit and icons
import UIkit from 'uikit'
import Icons from 'uikit/dist/js/uikit-icons'

UIkit.use(Icons)
window.UIKit = UIkit

// Import and initialize the package's JS
import LaravelUikit from '../../vendor/sowrensen/laravel-uikit/resources/js/laravel-uikit'
const laravelUikit = new LaravelUikit()
```

In your `app.scss` (create the file if it doesn't exists), paste the following:

```scss
@import "~uikit/src/scss/variables-theme.scss";
@import "~uikit/src/scss/mixins-theme.scss";
@import "~uikit/src/scss/uikit-theme.scss";
@import '~simplebar/dist/simplebar.min.css';
@import "../../vendor/sowrensen/laravel-uikit/resources/sass/laravel-uikit";
```

After that run `npm run dev` and you are good to go.