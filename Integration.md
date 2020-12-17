## JavaScript

### Without Vue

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

### With Vue

In your `bootstrap.js` file, paste the following block of code:
```js
// Import simplebar
import 'simplebar'

// Import UIKit and icons
import UIkit from 'uikit'
import Icons from 'uikit/dist/js/uikit-icons'

UIkit.use(Icons)
window.UIKit = UIkit
```

Now in your `app.js` file do as following:

```js
require('./bootstrap')

import Vue from 'vue'


// Import package's JS
import LaravelUikit from '../../vendor/sowrensen/laravel-uikit/resources/js/laravel-uikit'

const app = new Vue({
  el: '#app',
  mounted() {
    // Initialize LaravelUikit
    const laravelUikit = new LaravelUikit()
  }
})
```

<hr>

## Stylesheets

In your `app.scss` (create the file if it doesn't exists), paste the following:

```scss
// UIKit stylesheets
@import "~uikit/src/scss/variables-theme.scss";
@import "~uikit/src/scss/mixins-theme.scss";
@import "~uikit/src/scss/uikit-theme.scss";

// Simplebar stylesheet
@import "~simplebar/dist/simplebar.min.css";

// Package stylesheet
@import "../../vendor/sowrensen/laravel-uikit/resources/sass/laravel-uikit";
```

After that run `npm run dev` and you are good to go.
