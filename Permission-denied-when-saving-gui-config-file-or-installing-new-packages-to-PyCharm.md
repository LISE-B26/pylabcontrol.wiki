The path to the last gui config gets saved into site-packages (when installed via pip).
This causes issues on Windows 10 where the user might not have write access to this folder (I think that is now the standard for Win10).

To give access go to `site-packages` => `right click` => `properties` => `security` => `add write access to user`.

A similar issue also occurs for installing new packages to PyCharm. The reason is again not having access to site-packages.