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

# Installation
While it's easy to install with just one command you can also do a Manual Installation and a Make Installations, **Also Install the nessary dependencies first**

## Make Installation
**SweetBerry**
```sh
git clone https://github.com/Deathemonic/SweetDots
cd SweetDots
make -s
```
**SweetBSP**
```sh
git clone https://github.com/Deathemonic/SweetDots -b bspwm
cd SweetDots
make -s
```

## Manual Installation
**SweetBerry**
```sh
git clone https://github.com/Deathemonic/SweetDots
cd SweetDots
```
Copy the ``berry`` folder to ``~/.config``
```sh
cp -rf berry ~/.config/
```
Make the scripts excutables
```sh
chmod +x ~/.config/berry/bin/*
chmod +x ~/.config/berry/bin/eww/*
chmod +x ~/.config/berry/bin/polybar/*
chmod +x ~/.config/berry/bin/rofi/*
chmod +x ~/.config/berry/eww/scripts/*
chmod +x ~/.config/berry/autostart
```
Copy the ``.desktop`` file to xsessions in order for a display manager to see berrywm
```sh
sudo cp misc/berry.desktop /usr/share/xsessions/
```

**SweetBSP**
```sh
git clone https://github.com/Deathemonic/SweetDots -b bspwm
cd SweetDots
```
Copy the ``bspwm`` folder to ``~/.config``
```sh
cp -rf bspwm ~/.config/
```
Make the scripts excutables
```sh
chmod +x ~/.config/bspwm/bin/*
chmod +x ~/.config/bspwm/bin/eww/*
chmod +x ~/.config/bspwm/bin/polybar/*
chmod +x ~/.config/bspwm/bin/rofi/*
chmod +x ~/.config/bspwm/eww/scripts/*
chmod +x ~/.config/bspwm/bspwmrc
```

# Extra Setups
Here you can install the pastel them on the ports: gtk, cursors, folders, vscode, vim, and spotify

### GTK
**Prebuild**

Clone the SweetDots repository if you haven't done it, If you already clone it skip this part
```sh
git clone https://github.com/Deathemonic/SweetDots
cd SweetDots
```

Copy the prebuild GTK theme to the system theme folder and extract it using tar
```sh
sudo cp misc/gtk/* /usr/share/themes/
sudo tar -xf /usr/share/themes/Pastel.tar.xz
```

You can remove the tar if your done extracting it
```sh
sudo rm /usr/share/themes/Pastel.tar.xz
```

**Building**

Clone my Pastel repository
```sh
git clone https://github.com/Deathemonic/Pastel -b gtk
cd Pastel
```

And go to the scripts directory and run the ``build.sh`` and the ``install.sh``

```sh
cd scripts
./build.sh && ./install.sh -t pink -c dark --tweaks black rimless
```

(Note: If the ``build.sh`` don't work edit the lines that have ``..`` with the parent directory)

### Cursors

**Prebuild**

Clone the SweetDots repository if you haven't done it, If you already clone it skip this part
```sh
git clone https://github.com/Deathemonic/SweetDots
cd SweetDots
```

Copy the prebuild cursor theme to the system icon folder and extract it using tar
```sh
sudo cp misc/cursors/* /usr/share/icons/
sudo tar -xf /usr/share/icons/Pastel.tar.xz
```

You can remove the tar if your done extracting it
```sh
sudo rm /usr/share/icons/Pastel.tar.xz
```

**Building**

Clone my Pastel repository
```sh
git clone https://github.com/Deathemonic/Pastel -b cursors
cd Pastel
```

And make install it
```sh
make build && make install
```

### Folders

**Prebuild**

Clone the SweetDots repository if you haven't done it, If you already clone it skip this part
```sh
git clone https://github.com/Deathemonic/SweetDots
cd SweetDots
```

Copy the prebuild Folder theme to the system icon folder and extract it using tar
```sh
sudo cp misc/folders/* /usr/share/icons/
sudo tar -xf /usr/share/icons/Pastel-Folders.tar.xz
```

You can remove the tar if your done extracting it
```sh
sudo rm /usr/share/icons/Pastel-Folders.tar.xz
```
**Building**

Install the [papirus icon theme](https://github.com/PapirusDevelopmentTeam/papirus-icon-theme)

We gonna use the catppuccin flamingo folders because the Pastel recolored was deleted

Clone the catppuccin folders repository
```sh
git clone https://github.com/catppuccin/papirus-folders.git
cd papirus-folders
```

Copy the ``src`` to ``/usr/share/icons/Papirus/``
```sh
sudo cp -r src/* /usr/share/icons/Papirus
```

Now run the install script
```sh
./papirus-folders -C cat-flamingo --theme Papirus-Dark
```

### Spotify
First you need spicetify installed

Copy and paste this command in your terminal to install spicetify if you haven't install it yet
```sh
curl -fsSL https://raw.githubusercontent.com/spicetify/spicetify-cli/master/install.sh | sh
curl -fsSL https://raw.githubusercontent.com/spicetify/spicetify-marketplace/main/install.sh | sh
```

And then copy and paste this command in your terminal to install the comfy-pastel theme
```sh
curl -fsSL https://raw.githubusercontent.com/Deathemonic/Pastel/comfy/install.sh | sh
```

(Note: The CSS isn't perfect there still more to be fix)

### NvChad
First install ``neovim``

If NvChad already is installed remove it
```sh
rm -rf $config/nvim && rm -rf $HOME/.local/share/nvim && rm -rf $HOME/.cache/nvim
```

Now Install my fork of NvChad
```sh
git clone https://github.com/Deathemonic/Pastel.git $HOME/.config/nvim -b NvChad --depth 1
nvim +'hi NormalFloat guibg=#1e222a' +PackerSync
```

And neovim will open just wait for it done downloading and compiling after it's done just quit out of it

Type this to exit the PackerSync window
```sh
q
```
and type this to exit neovim
```sh
ESC + :q
```

### VSCode
If you have VSCode your directory is

``~/.vscode``

If you have VSCodium your directory is

``~/.vscode-oss``

Now clone the VSCode theme from my Pastel repository
```sh
git clone https://github.com/Deathemonic/Pastel ~/[VSCode Directory]/extensions/Pastel -b vscode
```

Now open VSCode and type

``Ctrl + K and Ctrl + T``

and select ``Pastel``

### YouTube
1. Install [Enhancer for Youtube](https://www.mrfdev.com/enhancer-for-youtube)

2. Then left click on the extension and scroll down until you can see the backup section

3. After than copy the contents from [youtube](https://github.com/Deathemonic/Pastel/blob/youtube/youtube) text from my Pastel Repository from the ``youtube`` branch

4. Click Import from the extension and paste in the box and click import again


### Github
1. Install [Github Redefine](https://github.com/refined-github/refined-github) 

2. Then right click the extension and go to manage extension/preferences (depends on the browser) 

3. After that copy the contents from [github.css](https://github.com/Deathemonic/Pastel/blob/github/github.css) from my Pastel Repository from the ``github`` branch and paste it to ``Custom CSS``

### Startpage
For the startpage we gonna use fork of Ocean-Startpage with pastel colors

Clone the pastel startpage from my pastel repository
```sh
git clone https://github.com/Deathemonic/Pastel -b startpage ~/.startpage
```

* Firefox:

  Type ``about:preferences#home`` in your address bar and now you will see ``Homepage and new windows`` and click where it says ``Firefox Home (Default)`` and switch it to ``Custom URLs``. Then put the box the startpage **index.html** it should be on ``~/.startpage/index.html``. The box should say ``file:///home/[user]/.startpage/index.html`` (replace your ``user`` with your ***home username***)

* Chrome:

  WIP

### FirefoxCSS
You can use cascade with pastel colors

Clone the custom cascade from my pastel repository
```sh
git clone https://github.com/Deathemonic/Pastel -b cascade
cd Pastel
```

Then open firefox and type ``about:config`` into your URL bar. Click on the I accept the risk button if you're shown a warning

Seach for ``toolkit.legacyUserProfileCustomizations.stylesheets``, ``layers.acceleration.force-enabled``, ``gfx.webrender.all`` and ``svg.context-properties.content.enabled`` and set them to **``true``**

Go to your profile directory:

(###### = random characters and numbers)

* Linux: ``~/.mozilla/firefox/######.default-release/`` 

Then create a folder called ``chrome`` in your profile directory

Now copy the ``userChrome.css`` from the cloned repo

_Make sure that you are still in the ``Pastel`` directory_
```sh
cp userChrome.css ~/.mozilla/firefox/######.default-release/
```

Now restart firefox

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