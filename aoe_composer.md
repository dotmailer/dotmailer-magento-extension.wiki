# How to install extention using AOE_Composer

Add the required info for the extension and the url of repository into composer.json as on this example

```
 {
  "repositories": [
    {
      "type": "composer",
      "url": "http://packages.firegento.com"
    },
    {
      "type": "vcs",
      "url": "https://github.com/dotmailer/dotmailer-magento-extension.git"
    },
    {
      "type": "vcs",
      "url": "https://github.com/AOEpeople/composer-installers.git"
    }
  ],
  "extra":{
    "magento-root-dir": "./",
    "magento-deploystrategy":"copy"
  },
  "require": {
    "aoepeople/composer-installers": "*",
    "dotmailer/dotmailer-magento-extension": "*",
    "aoepeople/aoe_scheduler": "*",
    "pulsestorm/magento-better404": "*",
    "magento-hackathon/magento-composer-installer": "^3.0"
  }
} 
```

* run modman deploy-all