## Install Language pack

    composer require splendidinternet/mage2-locale-de-de
    rm pub/static/frontend/Magento/luma/de_DE/js-translation.json
    php bin/magento setup:static-content:deploy de_DE

## Install Magesetup

    composer config repositories.firegento_magesetup vcs git@github.com:firegento/firegento-magesetup2.git
    composer require firegento/magesetup2:dev-develop
    bin/magento module:enable FireGento_MageSetup
    bin/magento setup:upgrade
    bin/magento magesetup:setup:run <countrycode>

## Deploy Static Content
as root

    php bin/magento setup:static-content:deploy
    php bin/magento setup:static-content:deploy de_DE

## WATCH OUT
Set correct user:group (chown)

    chown -R bitnami:daemon htdocs
