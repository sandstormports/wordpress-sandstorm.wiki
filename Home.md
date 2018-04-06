Welcome to the wordpress-sandstorm wiki!


The list of files which have been changed to make Wordpress run on Sandstorm is as follows.

- [x] wp-admin/includes/class-wp-plugin-install-list-table.php
upload is the only plugin installation option, see https://github.com/wpsandstorm/wordpress/commit/26319d82314d639d757f19cbadd6f364b036aac9#diff-652e50c8b44e42875378115bdb26c1bc

- [ ] wp-admin/includes/class-plugin-upgrader-skin.php
- [ ] wp-admin/includes/class-theme-upgrader-skin.php
- [ ] wp-admin/includes/class-bulk-plugin-upgrader-skin.php
- [ ] wp-admin/includes/class-bulk-theme-upgrader-skin.php
- [ ] wp-admin/includes/class-plugin-installer-skin.php
- [ ] wp-admin/includes/class-theme-installer-skin.php
- [ ] wp-admin/includes/class-language-pack-upgrader-skin.php
There are no target=_parent attributes anymore, see https://github.com/wpsandstorm/wordpress/commit/81760f7b90ce3c347b72748f7c68935d6149493e

- [x] wp-admin/install.php
It is still possible to simply replace the file with Drews version.

- [x] wp-admin/plugin-install.php
hide the 'Browse' button on the plugin upload page, see https://github.com/wpsandstorm/wordpress/commit/802fca463d3a1ef19c35864ea812f12d24d21ace#diff-ca786a5013d5f6bca8d92163c8177813

- [x] wp-admin/plugins.php
remove a usage of wp_get_referer, see https://github.com/wpsandstorm/wordpress/commit/db22b21e58dfbc6b2e752334cf7597234591e121#diff-4f90fb5ca9a2b55035d1d3ff7bbe52ae

- [x] wp-admin/theme-install.php (not implemented yet)
upload is the only plugin installation option https://github.com/wpsandstorm/wordpress/commit/26319d82314d639d757f19cbadd6f364b036aac9#diff-0af40da30c4283e4ae06087016ccad05

- [x] wp-admin/themes.php
upload is the only plugin installation option 
https://github.com/wpsandstorm/wordpress/commit/c897042b663ff0545cf8ebda418314625a7b780e#diff-baa9c214e3125e5b5892e68e69b309ed

- [x] wp-admin/user-new.php
new user instructions, see https://github.com/wpsandstorm/wordpress/commit/428cf2d8859639d45755242253c19d6466f0fa77#diff-202a404144d29388123d7075b098d345

- [x] wp-content/install.php
New file, see https://github.com/wpsandstorm/wordpress/blob/master/wp-content/install.php

- [x] wp-content/mu-plugins
New file, see https://github.com/wpsandstorm/wordpress/blob/master/wp-content/mu-plugins

- [x] wp-content/plugins/hello.php
deleted file

- [x] wp-content/plugins/sqlite-integration
New file, see https://github.com/wpsandstorm/wordpress/blob/master/wp-content/plugins/sqlite-integration

- [x] wp-content/plugins/wordpress-importer/languages/wordpress-importer.pot
- [x] wp-content/plugins/wordpress-importer/parsers.php
- [x] wp-content/plugins/wordpress-importer/readme.txt
- [x] wp-content/plugins/wordpress-importer/wordpress-importer.php
all 4 new, see https://github.com/wpsandstorm/wordpress/tree/master/wp-content/plugins/wordpress-importer -> this maybe needs an update too

- [x] wp-includes/admin-bar.php
Ignored this change, see https://github.com/wpsandstorm/wordpress/commit/1585fcb91fa0bfa810accc1123d82278e2346c4a

- [x] wp-includes/media.php
Ignored changes, have to test if it's still an issue first. See: https://github.com/wpsandstorm/wordpress/commit/fb930204f1ceb4565b32fe84121e55819faee812#diff-297bf46a572d5f80513d3fed476cd2a2