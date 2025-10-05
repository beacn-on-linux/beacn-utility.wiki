## Automatic Update Sites

The automatic update sites for the Beacn Utility are generated and built through github actions, the install scripts are small scripts which will do the following:

1. Determine which package managers are available on your system (apt, dnf, yum, zypper, flatpak, yay, paru and pamac)
2. Present an option (if more than one) as to which method you'd like to use to install
3. Download a script relevant to your platform, then prompt to run it (with a file path for additional validation)
4. That script will then fetch and configure an update site for your distribution that points at the Beacn Utility repositories
5. It will then install the Beacn Utility from that repository.

All the scripts are available in the [Beacn Utility Repo](https://github.com/beacn-on-linux/beacn-utility-repo) project, under `repo/scripts`.


## How it's built
The [Beacn Utility Repo](https://github.com/beacn-on-linux/beacn-utility-repo) is a 'barebones' repository, that contains static files necessary to build distro specific repositories. The 'meat and potatoes' of the repository is handled via Github actions (specifically [this one](https://github.com/beacn-on-linux/beacn-utility-repo/blob/main/.github/workflows/deploy.yml)). The action performs the following tasks:

1. Check the Beacn Utility repository for the latest utility release
2. Fetch the .deb and .rpm file from that release, and place them into the correct repository locations
3. Fetch the flatpak build information from the [flatpak repository](https://github.com/beacn-on-linux/beacn-utility-flatpak)
4. Build the flatpak from the latest release sources, and place it into the correct repository location
5. Sign all packages using the Beacn on Linux GPG Key
6. Complete repository configuration, and upload to github pages

## Notes on Validity
Publishing to the Github pages can *ONLY* be performed by a GitHub Action, so everything end-to-end can be validated and confirmed. All the packages are signed with a PGP key attached to the Beacn-on-Linux organisation, which cannot be viewed by anyone, and has only been made available to the github actions.


# Still Unsure?
It's always good to be cautious when installing any piece of software, especially if there's a potential for auto-updating to something malicious. I try as hard as I can to prevent the specific need to trust me by keeping everything as transparent as is humanly possible by using github actions to ensure there are no manual processes involved, everything is in the repository.

But there's always the option to download the source code, and build the application yourself if you want to be sure!

Feel free to reach out if you have any questions!