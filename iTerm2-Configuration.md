This guide is useful if you are transitioning from MacOS Terminal.app and want to get started with basic key bindings you're used to, such as using the option key as meta for left and right arrows. We will also set up Nerd Fonts and a color profile.

This quick guide was captured on MacOS and has not been tested on Windows. Contributions are welcome.

#### 1. Install iTerm2
```sh
brew install --cask iterm2
```
#### 2. Install a Nerd font
```sh
brew install --cask font-meslo-lg-nerd-font
```
#### 3. Download a Color Profile

* Here is a great color profile [@josean-dev](https://github.com/josean-dev) has created in which I use in other areas: [coolnight.itermcolors](https://github.com/josean-dev/dev-environment-files/blob/main/coolnight.itermcolors)

* Download the raw file to your Downloads folder. We will use this shorty in step 7. This color profile will also be used in bat themes.

#### 4. Set Option Keys to Use Escape Sequence (MacOS)

1. Go to Settings > Profiles > Default > Keys > General
2. Select Esc+ to enable the option key to work with left and right arrow keys.

![SCR-1-iterm2](https://github.com/MrCee/Synology-Homebrew/assets/10969457/a25a3de9-a5f3-4ce2-bb9f-904c74de2be3)

#### 5. Set Key Mapping Similar to Terminal.app (MacOS)

1. Go to Settings > Profiles > Default > Keys > Key Mappings
2. Select Presets > Terminal.app compatibility

![SCR-2-iterm2](https://github.com/MrCee/Synology-Homebrew/assets/10969457/2db1705d-17f7-4575-8766-417c824233e0)
![SCR-3-iterm2](https://github.com/MrCee/Synology-Homebrew/assets/10969457/5316ea64-b48c-4595-910f-c2f0525ae9bc)

#### 6. Set Nerd Font

1. Go to Settings > Profiles > Default > Text > Font
2. Select any Meslo Nerd Font installed earlier. There are a few options offering different heights and spacing.
 
![SCR-4-iterm2](https://github.com/MrCee/Synology-Homebrew/assets/10969457/3841a09b-5916-4bb3-936b-e02f69505722)

#### 7. Set Color Profile

1. Go to Settings > Profiles > Default > Colors
2. Select Color Presets > Import first, then select the file coolnight.itermcolors downloaded in Step 3.

![SCR-5-iterm2](https://github.com/MrCee/Synology-Homebrew/assets/10969457/1ece5f10-51ee-4b59-9767-11ba06d10a4a)
![SCR-6-iterm2](https://github.com/MrCee/Synology-Homebrew/assets/10969457/9e3dd099-f638-4adc-bebe-14247d158015)

That's it! 