Welcome to the wordpress-sandstorm wiki!

## Changed Files
The list of files which have been changed to make Wordpress run on Sandstorm is as follows.

Remove `target=_"parent"` attributes to avoid the admin interface to leave the grain frame in Sandstorm. 
- [ ] wp-admin/includes/class-bulk-plugin-upgrader-skin.php
- [ ] wp-admin/includes/class-bulk-theme-upgrader-skin.php
- [ ] wp-admin/includes/class-language-pack-upgrader-skin.php
- [ ] wp-admin/includes/class-plugin-installer-skin.php
- [ ] wp-admin/includes/class-plugin-upgrader-skin.php
- [ ] wp-admin/includes/class-theme-installer-skin.php
- [ ] wp-admin/includes/class-theme-upgrader-skin.php

Upload is the only plugin installation option
- [x] wp-admin/includes/class-wp-plugin-install-list-table.php
See https://github.com/wpsandstorm/wordpress/commit/26319d82314d639d757f19cbadd6f364b036aac9#diff-652e50c8b44e42875378115bdb26c1bc
- [x] wp-admin/theme-install.php (not implemented yet)
https://github.com/wpsandstorm/wordpress/commit/26319d82314d639d757f19cbadd6f364b036aac9#diff-0af40da30c4283e4ae06087016ccad05
- [x] wp-admin/themes.php
https://github.com/wpsandstorm/wordpress/commit/c897042b663ff0545cf8ebda418314625a7b780e#diff-baa9c214e3125e5b5892e68e69b309ed

Install.php
- [x] wp-admin/install.php
It is still possible to simply replace the file with Drews version.

hide the 'Browse' button on the plugin upload page
- [x] wp-admin/plugin-install.php
See https://github.com/wpsandstorm/wordpress/commit/802fca463d3a1ef19c35864ea812f12d24d21ace#diff-ca786a5013d5f6bca8d92163c8177813

remove a usage of wp_get_referer
- [x] wp-admin/plugins.php
see https://github.com/wpsandstorm/wordpress/commit/db22b21e58dfbc6b2e752334cf7597234591e121#diff-4f90fb5ca9a2b55035d1d3ff7bbe52ae

new user instructions
- [x] wp-admin/user-new.php
see https://github.com/wpsandstorm/wordpress/commit/428cf2d8859639d45755242253c19d6466f0fa77#diff-202a404144d29388123d7075b098d345

## New files
- [x] wp-content/install.php
see https://github.com/wpsandstorm/wordpress/blob/master/wp-content/install.php
- [x] wp-content/mu-plugins
see https://github.com/wpsandstorm/wordpress/blob/master/wp-content/mu-plugins
- [x] wp-content/plugins/sqlite-integration
see https://github.com/wpsandstorm/wordpress/blob/master/wp-content/plugins/sqlite-integration
- [x] wp-content/plugins/wordpress-importer/languages/wordpress-importer.pot
- [x] wp-content/plugins/wordpress-importer/parsers.php
- [x] wp-content/plugins/wordpress-importer/readme.txt
- [x] wp-content/plugins/wordpress-importer/wordpress-importer.php
all 4 new, see https://github.com/wpsandstorm/wordpress/tree/master/wp-content/plugins/wordpress-importer -> this maybe needs an update too

## deleted files
- [x] wp-content/plugins/hello.php


## ignored changes
have to test if it's still an issue first
- [x] wp-includes/admin-bar.php
see https://github.com/wpsandstorm/wordpress/commit/1585fcb91fa0bfa810accc1123d82278e2346c4a

- [x] wp-includes/media.php
see: https://github.com/wpsandstorm/wordpress/commit/fb930204f1ceb4565b32fe84121e55819faee812#diff-297bf46a572d5f80513d3fed476cd2a2