If your Gem wishes to use Jekyll Assets to provide Assets you can work around Jekyll's limitation on themes by providing a plugin within your theme and asking users to `gem "my_theme", :require => "plugin/path" which requires the theme files and and the theme stuff.  And within that include your own plugin that does the following:

```ruby
Jekyll::Assets::Hook.register :env, :init do
  append_path "path"
end
```

You should do that for all your sub-paths, just like Jekyll-Assets does on the users behalf.  So if you use true Jekyll Assets pathing you will have "path/css", "path/js", and "path/img" to hold your assets organizationally.