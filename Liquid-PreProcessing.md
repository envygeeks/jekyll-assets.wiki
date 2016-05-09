By default (whether `features.liquid` is true or false in your `_config.yml` under `assets`) we will process all files with the extension `.liquid`, so if you give us a file that ends with `.scss.liquid` we will parse the liquid and then we will parse the SCSS and finally output your `.css` file.

## Enabling PreProcessing for ***all*** files.

When `features.liquid` is set to true, we will process ***ALL*** files through Liquid, regardless of whether they have the ".liquid" extension. Use this at your own risk because it will interfere with things like HandleBars, which could be a big problem and will end up causing front-end errors for you.