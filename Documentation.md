# Dependencies

A complete list of dependencies needed (I can't be bother listing them with there install site and what are they used for)

* berry-git 
* bspwm-git
* sxhkd-git 
* polybar-git 
* picom-arian8j2-git 
* eww-git
* rofi 
* kitty
* dunst 
* gtk3 
* gtk-engine-murrine 
* gnome-themes-extra 
* alsa 
* alsa-utils 
* feh 
* volumectl 
* brightnessctl 
* bluetoothctl 
* playerctl 
* i3lock-color 
* ksuperkey 
* sddm 
* yad (Optional) 
* cava (Optional) 
* xclip 
* pulseaudio 
* pulseaudio-alsa 
* pulseaudio-bluetooth 
* xbrightness 
* xcolor 
* mpd (Optional) 
* mpc (Optional) 
* polkit-gnome 
* xfce4-power-manager 
* viewnior 
* maim 
* ttf-sarasa-gothic 
* ttf-jetbrains-mono 
* ttf-icomoon-feather 
* nerd-fonts-jetbrains-mono 
* lm_sensors 
* neovim 
* zscroll 
* papirus-icon-theme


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
WIP

### Github
WIP

### Startpage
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

# Keybinds

# Dependencies

A complete list of dependencies needed (I can't be bother listing them with there install site and what are they used for)

* berry-git 
* bspwm-git
* sxhkd-git 
* polybar-git 
* picom-arian8j2-git 
* eww-git
* rofi 
* kitty
* dunst 
* gtk3 
* gtk-engine-murrine 
* gnome-themes-extra 
* alsa 
* alsa-utils 
* feh 
* volumectl 
* brightnessctl 
* bluetoothctl 
* playerctl 
* i3lock-color 
* ksuperkey 
* sddm 
* yad (Optional) 
* cava (Optional) 
* xclip 
* pulseaudio 
* pulseaudio-alsa 
* pulseaudio-bluetooth 
* xbrightness 
* xcolor 
* mpd (Optional) 
* mpc (Optional) 
* polkit-gnome 
* xfce4-power-manager 
* viewnior 
* maim 
* ttf-sarasa-gothic 
* ttf-jetbrains-mono 
* ttf-icomoon-feather 
* nerd-fonts-jetbrains-mono 
* lm_sensors 
* neovim 
* zscroll 
* papirus-icon-theme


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
WIP

### Github
WIP

### Startpage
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
WIP

## BSPWM
WIP

## Berry
WIP

## BSPWM
WIP