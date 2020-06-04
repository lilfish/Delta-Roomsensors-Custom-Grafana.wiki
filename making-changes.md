# Setting up the project

> Grafana makes use of yarn, make sure you have this installed before trying to setup the project

The best way to setup the project is to pull the [official grafana github](https://github.com/grafana/grafana) and follow the following steps:

1. run ``yarn install --pure-lockfile``
2. run ``yarn run watch``
3. wait for it (should be around 53000 modules)

After you've ran ``yarn run watch`` the project is going to compile itself and re-compile each time you change a file.

# Making changes

To make changes in the front-end you should **not**  edit the scss files. These will be overwritten by the `.ts` and `.tsx` files located in the ``packages`` folder. You should edit your styling in the ``packages`` folder. The default style for dark, light and default theme can be found in `grafana/packages/grafana-ui/src/themes`.

> All the changes should be done in `grafana/packages/` or `public/app/ - component - `

# Seeing changes

If you stared ``yarn run watch`` it will only compile your changes but not show them. The fastest way to check your updates is to download the correct grafana for your operating system (in my case windows) and change the public folder with the new compiled public folder.

You can download grafana [here](https://grafana.com/grafana/download).