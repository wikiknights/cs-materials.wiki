Hello! This repository is public and open-source, as free as can be! While you can view to your heart's content, editing is restricted to members of Wiki Knights, an organization at the University of Central Florida. If you are such a member and want to make changes, let one of the club officers know and you will be added to the list of contributors.

To clone this repository, use `git clone --recurse-submodules` so that the pandoc-templates submodule is included. These templates are used for style and formatting when pandoc is converting to (primarily) HTML.

If there are changes to the pandoc-templates submodule not yet reflected in the main repository, these can be merged in with `git submodule update --remote`.

If this repository has already been cloned without submodules, or changes have been (remotely) made to submodules that are not yet reflected on your local instance, use `git submodule update --init --recursive` to initialize (if necessary) and update your local instance of the submodules. You can also use `git pull --recurse-submodules`.

To make changes to the pandoc-templates submodule, enter into the `./templates` directory and checkout the default branch with `git checkout master`. You can then make changes in this directory as if it were a separate project. Pushing changes is done with `git push`.

(See https://git-scm.com/book/en/v2/Git-Tools-Submodules for more details when using submodules.)