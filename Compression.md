By default we will enable compression in production and disable it in development because it can slow down your compile time considerably.  You can enable or disable compression with the following configuration:

```yml
assets:
  compress:
    js:  true
    css: true
```