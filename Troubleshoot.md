# Fixes
## Wallpapers are blurry, big, out of place

_The wallpapers in the repo is on ``1980x800`` so you need to download a higher resolution of the wallpaper in https://www.wallpaperflare.com/search?wallpaper=pastel and put them in the config directory. For info [here](https://github.com/Deathemonic/SweetDots/wiki/Documentation#wallpaper-resolution)_

## My system is kinda laggy

_It's due to zscroll is executing the playerctl in the background you can kill it using:_ 
```sh
killall zscroll
```
_But this disable this music module in your bar ``polybar & waybar`` if you want to keep the module and remove the scroll you can do this method:_
  * Polybar
    
    _Replace the ``modules.ini`` in **line 41** with ``exec = $HOME/.config/[your current window manager]/bin/polybar/status`` or just disable the module entirely remove the **lines 32-67** and also remove the **line 46** from ``$HOME/.config/[your current window manager]/polybar/config.ini`` with it says ``module-center``_

  * Waybar
   
    _Still working for a fix_

## Still lags even disabling the music module

_You probably need to do a restart or it could be a picom problem which is unlikely but if is you can just remove the``picom.conf`` from ``$HOME/.config/[your current window manager]/picom.conf`` there's also uninstalling ``playerctl`` but this can disable some music functionality_

# FAQ
* **Will this conflict with my configs?**

_No, Because this has it's own folder isolation so your configs in ``~/.config``_

* **Will this be maintain or update?**

_Probably not because I have other projects to do so I can't do anything that overhaul the dotfiles, I probably fix or correct some stuff and added more Window Manager and that's It. This just a side hobby this isn't my daily desktop because I switch desktop all the time_

* **Are you planning to add more Window Managers?**

_That is my goal is to make a window manager collection with the same style, configuration, simplicity, and the stucture as the pre exist window managers, ``Hypr, AwesomeWM, i3, qtile, herbstluftwm, openbox, and xfce`` are the things come in my mind when I plan to add something_

* **Will wayland be coming to your dotfiles?**

_Yes, I'm already working on ``sway, hyprland, and wayfire``_

# Tips And Tricks

* **You can open the resource, dashboard, and calendar panel without using keybinds**

_To open the calendar panel just left click at the time in your polybar, To open the resource panel just right click the power icon and middle click to open the dashboard_

* **Most of the polybar icons are clickable and scrollable**

_The Workspaces with circle icons are scrollable, You can control the volume and brightness by scrolling there icons in the top bar, The bluetooth icon and wifi icon are also clickable they will open the bluetooth menu and network menu_

* **The music module and dashboard can support browser playback**

_When you play on your browser like a youtube video it will show up on your polybar and it will scroll if the title is long same as the dashboard not only it support browser it support vlc, mpv, rhythmbox, and etc_