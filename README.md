# Stipa
> feathergrass, needlegrass (plant of the genus Stipa)

Simple and elegant Forgejo theme inspired by the Don steppes. Designed around single accent yellow and two base colors: pure white `#ffffff` and pure black `#000000`. Supports auto, light and dark modes.

## Installation
1. Put every `.css` file inside `$FORGEJO_CUSTOM/public/assets/css/`

    > To get your current `$FORGEJO_CUSTOM` use the Forgejo "Site Administration" UI. The path is stated on the `Configuration > Summary` page, in the `Custom file root path` entry.

2. Add theme (with all needed style options) to `THEMES` in your `app.ini` under the `[ui]` tag. 
    ```ini
    [ui]
    ...
    THEMES = stipa-auto, stipa-dark, stipa-light, ...
    ```

3. If needed select the default theme for all new users by setting `DEFAULT_THEME` under the `[ui]` tag.
    ```ini
    [ui]
    ...
    DEFAULT_THEME = stipa-auto
    ```
---

For more information about Forgejo themes, please refer to following resources:
- [Theming forgejo](https://blog.maximlucas.dev/posts/2025-08-28-theming-forgejo/)
- [Forgejo: Interface customization](https://forgejo.org/docs/next/admin/advanced/customization/)