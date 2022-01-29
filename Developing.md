Some useful information and tools if you're interested in working on the theme or making your own customisations.

## Useful Info
Most info is contained in [CONTRIBUTING.md](https://github.com/TakosThings/Fluent-Discord/blob/develop/.github/CONTRIBUTING.md#development).

## Useful Tools
These are some of the tools I use frequently. Vaguely ranked from most useful.
* [Windows UI Figma toolkit](https://www.figma.com/community/file/989931624019688277) - This is the primary source for almost everything on the theme. Extremely useful for finding which materials to use and sizing and positioning.
* [Character Map UWP](https://www.microsoft.com/en-nz/p/character-map-uwp/9wzdncrdxf41?cid=storebadge&ocid=badge&rtc=1&activetab=pivot:overviewtab) Windows Store app - Easily search and preview all the icons available in the icon fonts. Some icons also have 'alternative names' to help with finding the correct icon.
* [Segoe MDL2 Assets icons](https://docs.microsoft.com/en-nz/windows/apps/design/style/segoe-ui-symbol-font) on MS Docs - Like above, but on the Docs site. Less searchable and also longer to load each time. This is the Windows 10 variant.
* [Segoe Fluent Icons font](https://docs.microsoft.com/en-nz/windows/apps/design/style/segoe-fluent-icons-font) on MS Docs - Same as the last, but for the Windows 11 icon font.
* [Design toolkits and samples for Windows apps](https://docs.microsoft.com/en-nz/windows/apps/design/downloads/) on Microsoft Docs - This page is more or less just links for some of the above tools. Also has download links for the Segoe fonts if you're missing them, or are still on Windows 10 and want the Fluent icons.

### Extensions for VS Code
* [EditorConfig for VS Code](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig) - This extension is a hard requirement. It helps ensure formatting is standardised over the whole project.
* [Sass](https://marketplace.visualstudio.com/items?itemName=Syler.sass-indented) - Syntax highlighting and Intellisense for Sass. Very useful.
* [VisuBezier](https://marketplace.visualstudio.com/items?itemName=chriskirknielsen.visubezier) - Somewhat niche extension to visualise `cubic-bezier` animations in-editor.

### Other stuff
* `setTimeout(function(){ debugger; }, 5000);` - Paste in console to pause script execution. Useful for theming some pop outs