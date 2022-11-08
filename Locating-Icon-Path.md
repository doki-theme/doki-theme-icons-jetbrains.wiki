All icons provided by the plugin are done so by replacing the path of the existing icon with one provided by the plugin.

In order for me to change the icon, I need to know it's path.

If it's provided by the JetBrains platform you could visually search through the [All icons used by JetBrains products site](https://jetbrains.design/intellij/resources/icons_list/). Once located give me the `AllIcons` field (eg: AllIcons.Actions.CheckOut)

<img width="1187" alt="Screenshot 2022-11-08 at 5 22 16 AM" src="https://user-images.githubusercontent.com/15972415/200551697-b6afcceb-a630-44ea-8c76-2404d3bb8b38.png">


If you cannot find it (probably because it's in a plugin) here are the steps you need to follow to locate the icon's path:

1. [Enable Internal Mode within the IDE](https://plugins.jetbrains.com/docs/intellij/enabling-internal.html#7d9fca15)
2. [Use the UI Inspector](https://plugins.jetbrains.com/docs/intellij/internal-ui-inspector.html) it find the path of the icon.


https://user-images.githubusercontent.com/15972415/198893112-404b61aa-cd68-437b-b2f8-14db081f1efb.mp4

