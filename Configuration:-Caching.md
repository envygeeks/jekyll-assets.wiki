By default Jekyll assets will cache your assets for you into the `.asset-cache` folder. If you plan to change the cache folder, please make sure to add that folder to your exclude list in Jekyll or you will generate over and over and over again, `.` folders are not ignored by default in Jekyll.

## Disabling Caching

You can disable caching by adding the following to your configuration:

```yml
assets:
  cache: false
```

## Changing the cache folder

The cache folder is entirely configurable, if you wish to keep caching but change the name (or location -- as long as it's within Jekyll's root folder) you can do the following in your configuration file:

```yml
assets:
  cache: .my_cache_folder
```