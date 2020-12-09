The `navbar` group lets you customize the top navigation bar. With first two keys, the background color and other styles can be adjusted.

1. `background`: The background color of the top navigation bar. This key accepts CSS properties e.g., linear-gradient. (required)
2. `extra_classes`: When you change the background class, you may have to change the forecolor for better contrast. With this key, you can set extra classes needed for that purpose. (optional)

## Logo Subgroup

This subgroup configures the section where brand name and logo is displayed on the left side of the navigation bar. There are four keys:

1. `link`: The **href** of this section. (required)
2. `classes`: UIKit classes applied on the whole section. (required)
3. `display_image`: If set to `false`, only brand name will be displayed in this section. Also, before enabling this, don't forget to set a `brand_logo`. See [how to set a brand logo in this section](https://github.com/sowrensen/laravel-uikit/wiki/Title,-Brand-Name,-and-Logo#brand-name-and-logo).
4. `image_classes`: Classes applied on the logo image only. (required)

## User Section Subgroup

For an authenticated user, on the rightmost side of the navigation bar a user section will be displayed. The keys are:

1. `enabled`: Pretty self explanatory. You can entirely disable this user section if you want. (required)
2. `icon`: Define which UIKit icon should be placed for the menu. (required)
3. `image_classes`: While hovering on the icon, a dropdown will be displayed with the user name, avatar, and link to profile and logout. Specify classes that should be applied on the user avatar. (optional)

> Note: To display the user avatar you should define a `getAvatar()` method in the User class. The method should return the path of the image or a placeholder.

[[assets/user-section.png|alt=User Section]]
