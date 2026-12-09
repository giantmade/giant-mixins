# Giant Mixins

Provides commonly used functionality in a neat package to help keep our codebases DRY.

## Installation

To install the standard app with no extras simply run

    $ uv add giant-mixins

However if your project has django-cms installed then you can make use of the full range of mixins in this app. For this, install the package with the extra dependencies,

    $ uv add "giant-mixins[cms]"

You should then add `"mixins"` to the `INSTALLED_APPS` in your settings file.
