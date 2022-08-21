## Change wallpaper

### Desktop Wallpaper

_To change the wallpaper go to **``~/.config/sweetconfigs-xorg/bin/system/autostart``** in [line 30](https://github.com/Deathemonic/SweetDots/blob/190291bad1a1d1af022c8c2bb83bd596451687fc/sweetconfigs-xorg/bin/system/autostart#L30), there you can see a string called ``feh --bg-fill -r -z $HOME/.config/sweetconfigs-xorg/wallpapers/stairs.png &`` change it to ``$HOME/.config/sweetconfigs-xorg/wallpapers/stairs.png`` to the path of the new wallpaper_

### Use other wallpaper engine

_If you want to use [``nitrogen``](https://github.com/l3ib/nitrogen/) instead of [``feh``](https://feh.finalrewind.org/) you can just remove [line 30](https://github.com/Deathemonic/SweetDots/blob/190291bad1a1d1af022c8c2bb83bd596451687fc/sweetconfigs-xorg/bin/system/autostart#L30) from **``~/.config/sweetconfigs-xorg/bin/system/autostart``** and replace it with ``nitrogen --restore &``, same goes for other wallpaper engines_

### Lockscreen Wallpaper

_To change the wallpaper for the lockscreen go to **``~/.config/sweetconfigs-xorg/bin/utilities/lockscreen``** in [line 3](https://github.com/Deathemonic/SweetDots/blob/190291bad1a1d1af022c8c2bb83bd596451687fc/sweetconfigs-xorg/bin/utilities/lockscreen#L3), there you can see a string called ``i3lock --fill -i $HOME/.config/sweetconfigs-xorg/wallpapers/cube.png`` change it to ``$HOME/.config/sweetconfigs-xorg/wallpapers/cube.png`` to the path of the new wallpaper_

## Weather Widget

_You need to give your [openweather.com](https://home.openweathermap.org/users/sign_in) ``api key`` and ``id`` in **``~/.config/sweetconfigs-xorg/eww/scripts/weather``**. The ``key=""`` is your openweather api key put the key inside the parenthesis, the ``id=""`` is the ID of the city you want to track the weather. (You might have to wait a few minutes or hours in order it to work)_

## Lag problems

### Zscroll

_The scrolling feature for the top bars can cause lag to fix it you need to replace it with a static music info_

- Polybar

_To replace it go to **``~/.config/sweetconfigs-xorg/polybar/module.ini``** in line 42, there you will see ``exec = $HOME/.config/sweetconfigs-xorg/bin/bar/status scroll-toggle`` change it to ``exec = $HOME/.config/sweetconfigs-xorg/eww/scripts/music title-artist
``, these should reduce the lag_

- Eww

_To replace it go to **``~/.config/sweetconfigs-xorg/eww/src/yuck/widgets/top-panel.yuck``** in line 37, there you will see ``{music-scroll}`` change it to ``{title-artist}``_

### Eww Top Panel

_The eww version of the top bar can cause lag also you need to replace it with polybar to reduce the lag_

_To do that go to **``~/.config/sweetconfigs-xorg/bin/system/bar``** in line 83, there you will see ``eww -c $HOME/.config/sweetconfigs-xorg/eww open top-panel`` change it to ``launch_bar``_

### Compositor

_The compositor / picom can also cause lag you need to use the normal backends instead on the experimental one and tweak the config_

- No experimental backends

_Go to **``~/.config/sweetconfigs-xorg/bin/system/compositor``** in line 8, there you will see instruction on how to do that_

- Tweak config

_To do that go to **``~/.config/sweetconfigs-xorg/picom/picom.conf``** there you can see ``shadow = true;`` and ``fading = true;`` set them to ``false`` that will reduce the lag. You can also use ``xrender`` as the backend in line 40 there you will see instruction on how to do it, there's also disabling round corners by setting ``corner-radius = 20;`` to ``0``_

### Scripts

_Scripts can also cause lag if you want you can disable them but some thing might broke so change something at you own risk, the scripts folder is located at ``~/.config/sweetconfigs-xorg/bin`` and ``~/.config/sweetconfigs-xorg/eww/scripts``_

## Resolution and Scaling

### Widget large / small fonts

- Font Config

_Check this wiki: https://wiki.archlinux.org/title/font_configuration and Man page: https://man.archlinux.org/man/fonts-conf.5 on how to configure the font config but essentially just change the ``width``, ``size``, and ``spacing``_

- Scss Tweaking

_You can also tweak the ``scss`` of the widget it's located at ``~/.config/sweetconfigs-xorg/eww/src/scss``, the ``style.scss`` contains global variables and ``colors.scss`` just contains the colors the thing you want to edit are inside those ``folder`` above / bellow those ``files``. You need to edit the ``font-size`` , ``margin``, and ``padding`` to best suit you resolution, if you don't have knowledge about ``css`` there some tutorials on the internet that teaches you about ``css`` ex. https://www.w3schools.com/w3css/default.asp, you don't need to learn everything just the basics like change the ``padding``, ``margin`` and ``fonts`` and the rest is up to you_

## Music

### Polybar

- Polybar keeps flashing ``No players found``

_This happens because your ``mpd`` isn't set up right or ``mpDris2`` isn't installed_

- MPD doesn't show

_Install ``mpDris2`` and copy the configuration from ``SweetDots/misc/mpDris2/mpDris2.conf`` to ``~/.config``_

### Top-Panel

- Music widget doesn't show

_Install ``playerctl`` and ``zscroll``, and also setup your ``mpd`` and install ``mpDris2``_

# FAQ
* **Will this conflict with my configs?**

_No and Yes, This won't config with your existing configs in your ``~/.config`` because everything it stored on a folder except for the ``Window Managers`` it self they will replace your pre existing **config directory** you might need to backup them first or if you run the install script they will be automatically backup in your ``~/.backups`` folder_

* **Will this be maintain or update?**

_Yes, Overtime I will add more window managers and will keep on improving some stuff until I make new dotfiles. Plus I haven't even finished the wayland version_

* **Why there's no battery stuff in your dotfiles?**

_Because I don't use battery stuff and my laptop doesn't have a battery, I was planning to add them but I don't know how should that work out so I scrap it_ 