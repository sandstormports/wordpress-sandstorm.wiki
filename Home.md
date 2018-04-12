This is the [Sandstorm](https://sandstorm.io) package of [WordPress](https://wordpress.com/). It depends on [this fork](https://github.com/wpsandstorm/wordpress) of WordPress.

![Wordpress main view](.sandstorm/app-graphics/wordpress_example_01.png)

## Build process

The current build process has a lot of steps which need to be done manually. Anybody who is able to heklp us automate them is welcome to comment and help.

- [ ] When a new Release of WordPress is available [download the ZIP file](https://wordpress.org/download/)
- [ ] Create a new branch from the master branch of our [working copy of Wordpress](https://github.com/wpsandstorm/wordpress) and name it like "4.9.4 branch"
- [ ] Update all files in the master branch with the ones from the downloaded zip file
- [ ] Take care that file permissions didn't change (you might need something like `find . -type f -exec chmod 644 {} + `)
- [ ] Apply all [necessary changes to the new branch to make Wordpress run on Sandstorm](https://github.com/wpsandstorm/wordpress-sandstorm/wiki/Changed-Files)
- [ ] Run `vagrant-spk dev` and do some testing
- [ ] If that seems to work do `vagrant-spk pack` 
- [ ] Creat draft of release on Github, add changelog
- [ ] Do some more detailed testing according to checklist (needs to be created)
- [ ] If all Ok release to app store
- [ ] Create final release on Github
