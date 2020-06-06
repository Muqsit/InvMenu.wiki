## Running InvMenu from `.phar`
### In a development environment
Download the [DEVirion plugin](https://github.com/poggit/devirion) and place the InvMenu `.phar` file in your `virions/` folder.
```
pmmp_folder
|-- plugins
|   `-- devirion.phar
|-- virions
|   `-- InvMenu.phar
```
### In a production environment
1. Convert your plugin to a `.phar` file.
2. Download the InvMenu `.phar` file.
3. Inject the virion into your plugin phar by running `bin/php7/bin/php path/to/InvMenu.phar path/to/yourplugin.phar`

## Running InvMenu from source
**There is NEVER a necessity to run InvMenu from source unless you are making modifications to the source.**<br>
Download the [DEVirion plugin](https://github.com/poggit/devirion) and place the InvMenu source folder in your `virions/` folder.
```
pmmp_folder
|-- plugins
|   `-- devirion.phar
|-- virions
|   |-- InvMenu-master
|      |-- src
|      `-- virion.yml
```