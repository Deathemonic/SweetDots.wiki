# Dependencies

A list of dependencies needed, I can't be bother listing them with there install site and what are they used for (May have different names for other distros)

* xorg
* base-devel
* git
* curl
* moreutils
* perl
* bspwm-git / bspwm-rounded-corners-git
* berry-git
* i3-next-gaps
* polybar-git 
* rofi
* rofi-emoji 
* rofi-greenclip
* alacritty 
* picom-arian8j2-git 
* dunst-git 
* eww-git 
* ffmpeg
* pipewire 
* pipewire-alsa 
* pipewire-pulse 
* pipewire-jack
* wireplumber
* alsa-utils 
* pamixer
* bluez 
* bluez-utils
* mpd 
* mpdris2-git
* brightnessctl
* playerctl 
* light 
* lm_sensors
* feh 
* i3lock-color 
* sddm (Optional)
* yad 
* xclip 
* scrot
* slop 
* gpick 
* xfce4-power-manager 
* zscroll 
* neovim 
* viewnior
* ttf-roboto
* ttf-sarasa-gothic
* ttf-jetbrains-mono
* nerd-fonts-jetbrains-mono
* ttf-material-icons-git
* gtk3 
* gtk4
* gtk-engine-murrine 
* gnome-themes-extra 
* papirus-icon-theme

If you have a dependencies problems please make a [issue](https://github.com/Deathemonic/SweetDots/issues)

# Configuring

## Resolution
My configs works better at 1280x800 so if you small or bigger than that you have to tweak something

This is mostly the EWW side

For the eww window position just edit the ``windows.yuck`` in your eww directory

```sh
vim ~/.config/[berry/bspwm]/eww/src/yuck/windows.yuck
```

For the lockscreen edit the ``style.scss`` from _line 23 collumm 14_
```sh
vim ~/.config/[berry/bspwm]/eww/src/scss/style.css
```
Change it to your liking

## Colors
All you have to edit if you want to change the color is:

* ``bin/eww/dashboard``
* ``cava/config``
* ``dunst/dunstrc``
* ``eww/src/scss/colors.scss``
* ``kitty/colors.conf``
* ``polybar/colors.ini``
* ``rofi/colors.rasi``
* ``autostart``

## Tweaks

### CJK
This is just for polybar for rofi and etc are in WIP

Edit ``polybar/config.ini`` _line 44 collumm 25_

And change it at your corresponding language ***J = Japanse, K = Korean, CL = Classical orthography, SC = Simplified Chinese, TC = Traditional Chinese Taiwan, HC = Traditional Chinese Hong Kong***

### Polybar Dots
Just add ``dot`` between the modules in ``polybar/config.ini`` _line 47_

### Profile picture
Replace ``eww/assets/profile.png`` with your own

### Wallpaper Resolution
To change the wallpaper resolution go to this sites: 

* https://www.wallpaperflare.com/classic-teal-car-die-cast-model-toy-car-pastel-colorful-wallpaper-zbiyz
* https://www.wallpaperflare.com/pink-corded-headphones-minimalism-pastel-studio-shot-colored-background-wallpaper-iko
* https://www.wallpaperflare.com/headphones-blue-pink-pastel-colors-bright-flat-lay-music-wallpaper-akjmt

And click the ``Choose resolution & download this wallpaper`` and choose what resolution is your monitor after you download it

Replace the old wallpapers from ``~/.config/[berry/bspwm]/wallpapers``

# Keybinds

## Berry
| Actions                            | Keys               |
| ---------------------------------- | ------------------ |
| Terminal                           | ``Win + Enter``    |
| Launcher                           | ``Win`` or ``Alt + F1`` |
| Dashboard                          | ``Win + D``        |
| Network                            | ``Win + N``        | 
| Run                                | ``Win + R``        |
| Window                             | ``Win + W``        |
| Power                              | ``Win + P``        |
| Screenshot                         | ``Win + S``        |
| Bluetooth                          | ``Win + B``        |
| File Manager                       | ``Win + E``        |
| Browser                            | ``Win + W``        |
| Text Editor                        | ``Win + G``        |
| Neovim                             | ``Win + Alt + V``  |
| File Manager (CLI)                 | ``Win + Alt + E``  |
| Htop                               | ``Win + Alt + H``  |
| Resources Panel                    | ``Win + Alt + R``  |
| Calendar Panel                     | ``Win + Alt + C``  |
| Lockscreen                         | ``Ctrl + Alt + L`` |
| Screenshot (Now)                   | ``Print``          |
| Screenshot (5 sec)                 | ``Alt + Print``    |
| Screenshot (10 sec)                | ``Shift + Print``  |
| Screenshot (Window)                | ``Ctrl + Print``   |
| Screenshot (Area)                  | ``Ctrl + Alt + Print`` |
| Brightness                         | _``You're brightness keys``_ |
| Volume                             | _``You're volume keys``_ |
| Music                              | _``You're music keys``_ | 
| Close App                          | ``Win + Shift + X`` |
| Reload Keybinds                    | ``Win + Esc`` |
| Shrink Window                      | ``Win + Shift + {Left,Down,Up,Right}`` |
| Move Window                        | ``Win + Ctrl + {Left,Down,Up,Right}`` |
| Snap Left                          | ``Win + Left``|
| Snap Right                         | ``Win + Right`` |
| Monocle Mode                       | ``Win + Up`` |
| Windowed Mode                      | ``Win + Down`` |
| Fullscreen Mode                    | ``Win + Space`` |
| Switch Workspaces                  | ``Win + {1-9}`` |
| Move Window to another Workspace   | ``Win + Shift + {1-9}`` |
| Toggle Titlebars                   | ``Win + T``  |
| Change Focus                       | ``Alt + Tab`` |
| Move Window to Center              | ``Win + C``  |
| Close Window                       | ``Win + X`` |
| Quit                               | ``Win + Shift + Q`` |

## BSPWM
| Actions                            | Keys               |
| ---------------------------------- | ------------------ |
| Terminal                           | ``Win + Enter``    |
| Launcher                           | ``Win`` or ``Alt + F1`` |
| Dashboard                          | ``Win + D``        |
| Network                            | ``Win + N``        | 
| Run                                | ``Win + R``        |
| Window                             | ``Win + W``        |
| Power                              | ``Win + P``        |
| Screenshot                         | ``Win + S``        |
| Bluetooth                          | ``Win + B``        |
| File Manager                       | ``Win + E``        |
| Browser                            | ``Win + W``        |
| Text Editor                        | ``Win + G``        |
| Neovim                             | ``Win + Alt + V``  |
| File Manager (CLI)                 | ``Win + Alt + E``  |
| Htop                               | ``Win + Alt + H``  |
| Resources Panel                    | ``Win + Alt + R``  |
| Calendar Panel                     | ``Win + Alt + C``  |
| Lockscreen                         | ``Ctrl + Alt + L`` |
| Screenshot (Now)                   | ``Print``          |
| Screenshot (5 sec)                 | ``Alt + Print``    |
| Screenshot (10 sec)                | ``Shift + Print``  |
| Screenshot (Window)                | ``Ctrl + Print``   |
| Screenshot (Area)                  | ``Ctrl + Alt + Print`` |
| Brightness                         | _``You're brightness keys``_ |
| Volume                             | _``You're volume keys``_ |
| Music                              | _``You're music keys``_ | 
| Close App                          | ``Win + Shift + X`` |
| Reload Keybinds                    | ``Win + Esc`` |
| Kill Window                        | ``Ctrl + Alt + Esc`` |
| Quit Bspwm                         | ``Ctrl + Shift + Q`` |
| Reload Bspwm                       | ``Ctrl + Shift + R`` |
| Split (Horizontal)                 | ``Win + H`` |
| Split (Vertical)                   | ``Win + V`` |
| Preselect (Ratio)                  | ``Win + Ctrl + {1-9}`` |
| Fullscreen                         | ``Win + F`` |
| Floating                           | ``Win + Space`` |
| Pseudo Tiled                       | ``Win + Alt + P`` |
| Tiled                              | ``Win + Alt + T`` |
| Flags (Mark)                       | ``Win + Ctrl + M`` |
| Flags (Locked)                     | ``Win + Ctrl + L`` |
| Flags (Sticky)                     | ``Win + Ctrl + Y`` |
| Flags (Private)                    | ``Win + Ctrl + Z`` |
| Move Window                        | ``Win + Shift + {Left,Down,Up,Right}`` |
| Change Focus                       | ``Alt + Tab`` |
| Switch Workspace                   | ``Win + {1-8}`` or ``Ctrl + Alt + {Left, Right}`` |
| Switch Previous Workspace          | ``Win + Tab`` |
| Move Window to another Workspace   | ``Win + Shift + {1-8}`` |
| Expand Window                      | ``Win + Ctrl + {Left,Right,Up,Down}`` |
| Shrink Window                      | ``Win + Alt + {Left,Right,Up,Down}`` |
| Move Floating Window               | ``Space + Mouse`` or ``Alt + Shift + {Left,Down,Up,Right}`` |
| Preselect (Direction)              | ``Win + Ctrl + Alt + {Left,Right,Up,Down}`` |
| Cancel Preselect (Focused Node)    | ``Win + Ctrl + Space`` |
| Cancel Preselect (Focused Desktop) | ``Win + Ctrl + Shift + Space`` |
| Hide/Unhide  Window                | ``Win + Shift + I`` |