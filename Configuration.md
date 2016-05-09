Jekyll assets uses your default `_config.yml` built into Jekyll. A lot of our configuration transforms based on the `JEKYLL_ENV` variable set in your environment. Such as digesting and whether or not to enable the CDN. Some of them can be explicitly overridden but a few cannot right now. You should set your `JEKYLL_ENV=development` on your development machine and `JEKYLL_ENV=production` when building to push.

```yaml
assets:
  compress:
    css: false | true | default - development: false, production: true
    js: false | true | default - development: false, production: true

  #

  autowrite: true
  cache: false | directory | default: .asset-cache
  cache_type: memory | filesystem | default: filesystem
  cdn: https://cdn.example.com
  skip_baseurl_with_cdn: false
  skip_prefix_with_cdn: false
  prefix: "/assets"
  digest: true

  #

  assets:
    - "*.png"
    - "bundle.css"

  #

  sources:
    - _assets/css
    - _assets/images
    - _assets/javascripts
    - _assets/stylesheets
    - _assets/fonts
    - _assets/img
    - _assets/js

  #

  features:
    liquid: true | false | default: false
    integrity: true | false | default: false
    automatic_img_size: true | false | n(fixnum): 2,4,6,8 | default: true
    automatic_img_alt : true | false | default: true
```

## The Cache Folder

By default Jekyll assets will cache your assets for you (into the `.asset-cache` folder.) If you plan to change the `cache` folder, please make sure to add that folder to your `exclude` list in Jekyll or you will generate over and over and over again, `.` folders are not ignored by default in Jekyll.

## Your Source Folders

The listed resources in the example are all defaults. It should be noted that we append your sources instead of replace our resources with yours. So if you add `_assets/folder` then we will append that to our sources and both will work. ***NOTE: if you use our `_assets` base folder container as a base folder for your sprockets, we will not append our sources, we will only use that folder as the sole source (base folder.)***
