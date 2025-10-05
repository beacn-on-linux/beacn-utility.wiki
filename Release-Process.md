This is mostly for my records, to make sure everything goes smoothly, but these are the instructions for creating a new release.


## Beacn Utility
1) Update the Version in Cargo.toml, and run `cargo build`
2) Commit Cargo.toml and Cargo.lock to the repository
3) Run the [Publish Release Draft](https://github.com/beacn-on-linux/beacn-utility/actions/workflows/release.yml) Action
4) Create the Changelog, and Publish the release.

## Beacn Utility Flatpak
1) Edit `io.github.beacn_on_linux.beacn-utility.yml`, and update the utility tag in the `sources` section
2) Edit `io.github.beacn_on_linux.beacn-utility.metainfo.xml` and add the release to the `releases` section
3) Create a release, with the tag matching the Utility version

## Beacn Utility Repo
1) Run the [Deployment](https://github.com/beacn-on-linux/beacn-utility-repo/actions/workflows/deploy.yml) workflow

