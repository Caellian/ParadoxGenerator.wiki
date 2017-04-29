Versions file contains a list of all program versions which allows Paradox Generator to check if there are new updates available here on GitHub.

Every version is represented as a separate `<version>` tag. Every `<version>` tag must have an internal `<version>` tag which defines version number of each version. Version number must follow [Semantic Versioning](http://semver.org/) so code can work properly.

Version tags can also contain a `<name>` tag, a `<changelog>` tag and a `<download>` tag representing version name, changelog to display in update notifier and a download link respectively.