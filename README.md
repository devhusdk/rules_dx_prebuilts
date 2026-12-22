# rules_dx prebuilts

This repository holds compiled tools that [rules_dx](https://github.com/devhusdk/rules_dx) downloads, so that you don't have to compile them yourself.

You don't need to download anything from here by hand. rules_dx picks the right file for your machine and checks its SHA-256 before using it.

- Each release holds one tool. The end of its name is a hash of everything the tool was built from.
- The sources, build recipes and patches are in [rules_dx](https://github.com/devhusdk/rules_dx). Report problems there.
- A release that no version of rules_dx uses may be deleted.
- Each tool keeps its own license.
