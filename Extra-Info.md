# Features
* Dynamic music module and widget
* Dynamic Polybar Interface
* Custom Pastel Theme
* Dashboard
* Calendar Panel
* Resource Panel
* EWW lockscreen
* Better Directory Stucture
* Both Berry and BSPWM support (more soon)
* CJK support
* Animated compositor

# Directory Stucture
```sh
berry / bspwm
├─ bin
│  ├─ eww
│  │  ├─ cal
│  │  ├─ dashboard
│  │  ├─ eww
│  │  ├─ lock
│  │  └─ resources
│  ├─ polybar
│  │  ├─ bar
│  │  ├─ scroll
│  │  └─ status
│  ├─ rofi
│  │  ├─ askpass
│  │  ├─ bluetooth
│  │  ├─ confirm
│  │  ├─ launcher
│  │  ├─ network
│  │  ├─ power
│  │  ├─ run
│  │  ├─ screenshot
│  │  └─ window
│  ├─ brightness
│  ├─ compositor
│  ├─ dunst
│  ├─ programs
│  ├─ takeshot
│  └─ volume
├─ cava
│  └─ config
├─ dunst
│  ├─ icons
│  │  ├─ clock.svg
│  │  ├─ image.svg
│  │  ├─ loader.svg
│  │  ├─ moon.svg
│  │  ├─ sun.svg
│  │  ├─ volume-1.svg
│  │  ├─ volume-2.svg
│  │  ├─ volume-x.svg
│  │  └─ volume.svg
│  └─ dunstrc
├─ eww
│  ├─ assets
│  │  ├─ fallback.png
│  │  ├─ lockscreen.png
│  │  └─ profile.png
│  ├─ scripts
│  │  ├─ check
│  │  ├─ month
│  │  ├─ music
│  │  ├─ quotes
│  │  ├─ system
│  │  └─ weather
│  ├─ src
│  │  ├─ scss
│  │  │  ├─ widgets
│  │  │  │  ├─ calendar.scss
│  │  │  │  ├─ clock.scss
│  │  │  │  ├─ music.scss
│  │  │  │  ├─ profile.scss
│  │  │  │  ├─ quote.scss
│  │  │  │  ├─ resources.scss
│  │  │  │  └─ weather.scss
│  │  │  ├─ colors.scss
│  │  │  └─ style.scss
│  │  └─ yuck
│  │     ├─ variables.yuck
│  │     ├─ widgets.yuck
│  │     └─ windows.yuck
│  ├─ eww.scss
│  └─ eww.yuck
├─ kitty
│  ├─ colors.conf
│  ├─ kitty.conf
│  ├─ mappings.conf
│  └─ tabs.conf
├─ polybar
│  ├─ colors.ini
│  ├─ config.ini
│  ├─ decor.ini
│  ├─ modules.ini
│  └─ system.ini
├─ rofi
│  ├─ askpass.rasi
│  ├─ bluetooth.rasi
│  ├─ colors.rasi
│  ├─ confirm.rasi
│  ├─ launcher.rasi
│  ├─ networkmenu.ini
│  ├─ networkmenu.rasi
│  ├─ power.rasi
│  ├─ run.rasi
│  ├─ screenshot.rasi
│  └─ window.rasi
├─ sxhkd
│  └─ window.rasi
├─ wallpapers
│  ├─ pastel-car-blue.jpg
│  ├─ pastel-headphones-blue.jpg
│  └─ pastel-headphones-pink.jpg
├─ autostart (berry)
├─ bspwmrc (bspwm)
├─ picom.conf
└─ Xresources
```

# Notes

## Playerctl Only
~~Note that this rice only uses playerctl for music parts if you want to change it to mpd just edit some configs like ``bin/polybar/status`` and ``eww/scripts/music`` but you can still use mpc using your music function keys~~

For some reason mpd just work on my second test I don't why it didn't work when I was testing a dynamic music script

## No Libadwaita and Kvantum themes
Im still working in on libadwaita and for kvantum I don't know it will come

## More Window Managers
Yes, I will add more support for other windows manager except for awesome that I will make a new rice out of that

## Conflicts
This rice won't confict with your ``.configs`` because it's placed on it's on folder

## Battery is not shown in Eww
Because I don't a battery in my laptop

## Works in low end devices
Yes, It's completely lightweight that a my only toaster laptop I can find works fine