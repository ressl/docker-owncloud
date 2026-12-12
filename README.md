# ownCloud container

A 2015 Docker image based on ownCloud 8.2.1.

> **Archived.** This project is preserved for reference and is no longer maintained.

The image and linked containers below reflect the original deployment. The commands are kept as historical examples.

### Usage

To run it:

    $ docker run --detach --restart always --name owncloud -publish 80:80 -publish 443:443 --link mariadb:mysql --volume /srv/owncloud/data:/var/www/html/data --volume /srv/owncloud/config:/var/www/html/config safematix/owncloud

Then start any containers you want proxied with an redis link

    $ docker run -d --name owncloud -publish 80:80 -publish 443:443 --link mariadb:mysql --link redis:redis --volume /srv/owncloud/data:/var/www/html/data --volume /srv/owncloud/config:/var/www/html/config safematix/owncloud

## License

This repo is released under the GPLv3 License. See the bundled LICENSE file for details.
