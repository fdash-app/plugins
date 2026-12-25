# fdash plugins

Packages of plugins for [fdash](https://github.com/fdash-app/fdash), the web file manager, published by the fdash project.
Each version of a plugin is a [release](https://github.com/fdash-app/plugins/releases) with one package,
`<plugin id>-<version>.fdplug`.

**Free to use, no redistribution.** Each package has its `LICENSE` inside: you may install and use the unmodified package with fdash
free of charge, privately and in a company, and copy it for yourself. You may not distribute, sell, rent or modify it; link to this
repository instead. Parts by others keep their own licences, which are in the package too.

## Installing a plugin

fdash cannot fetch plugins by itself yet, so you upload the package:

1. Download the `.fdplug` file of the version you want from its release.
2. In the settings of fdash open "Plugins…", choose "Install plugin…" and pick the file.
3. Read what the plugin may do, confirm with "Install", then restart fdash from the notice.

Updates work the same way, with the newer package. fdash refuses a plugin that needs another version of the plugin API
than it has; the release says which one the plugin needs.

A plugin's code runs inside your fdash. Install only what you trust.

## The index

`fdash-plugins.json` lists all plugins and versions with the size and SHA-256 of each package. It is meant for a plugin manager
in a later version of fdash; no released fdash reads it. It is generated from the packages: changes made by hand
are lost or stop the next release.

The sources of the plugins are not public. For problems with a plugin use the issues of this repository.
