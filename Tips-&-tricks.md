## Be careful with the name of the java files
Do not name the java file with the same name as an existing java class that you will use, otherwise there will be conflicts.

## Adding the plugin
You can add the plugin with this command in an *administrator* PowerShell:
```
cordova plugin add ../path/to/my/plugin/relative/to/project --link
```

Which, according to the [documentation](https://cordova.apache.org/docs/en/12.x/guide/hybrid/plugins/index.html): 
"This creates a symbolic link instead of copying the plugin files, which enables you to work on your plugin and then simply rebuild the app to use your changes."

## Invalid Plugin! ..\cordova-plugin-keystore needs a valid package.json
The `package.json` can be automatically created with `plugman` from the information contained in the `plugin.xml` file:
```
npm install -g plugman
plugman createpackagejson /path/to/your/plugin
```

Note that the `package.json` will be generated where you ran the command and not in the plugin directory.

## Playing with the plugin

When modifying the `package.json`, `plugin.xml`, the name of some files or the package of the java files, **always remove the plugin from the app first.**
You can use those commands:
```
cordova plugin list # to get the name of the plugin
cordova plugin remove name-of-the-plugin
```

Otherwise undefined behavior can happen such as: 
* the plugin is compiled every time, but is not used and no error is thrown.
* the app is looking for an older version of the plugin and does not find it, resulting in a compilation or runtime error.
* the old plugin will still be returned by the `cordova plugin list` command, but it will not be possible to remove it.

When such a case happened, the app directory can quickly become dirty.
The fastest and safest ways to fix it is to delete the cordova app folder and recreate it (it may be necessary to reboot the computer to be able to delete it).

## Renaming files
Do not forget to verify if the path to the modified file is present in the `plugin.xml` and `package.json` file and to adapt it.

## Getting inspiration from other existing plugins or android website.
### [Android website](https://developer.android.com/)
* Up to date examples
* Often very basic code snippet that may not be sufficient
* Easy access to the documentation of functions

### Existing plugins
* Often incomplete or using deprecated API
* Can show some useful additional parameters that are not in the short code snippet of official documentation
