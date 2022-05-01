Welcome to the system-scripts wiki!

The following lines are kept in crontab

```
*/30 * * * *  /usr/local/bin/pull_data_from_plot.sh >> /Users/tsahoo/Library/Logs/pull_data_from_graham.log 2>&1
*/30 * * * *  /usr/local/bin/pull_data_from_graham.sh >> /Users/tsahoo/Library/Logs/pull_data_from_graham.log 2>&1
*/30 * * * *  /usr/local/bin/pull_data_from_cedar.sh >> /Users/tsahoo/Library/Logs/pull_data_from_cedar.log 2>&1
*/30 * * * *  /usr/local/bin/pull_data_from_feynman.sh >> /Users/tsahoo/Library/Logs/pull_data_from_feynman.log 2>&1
*/30 * * * *  /usr/local/bin/push_article_uw.sh >> /Users/tsahoo/Library/Logs/push_article_uw.log 2>&1
@reboot /usr/local/bin/remove_logs.sh > /dev/null 2>&1
```

Below lines are kept in any of the file.sh files.
```
#!/bin/bash
#rsync -avzhe ssh /Users/tsahoo/Documents/MyArticles/dipole_pimc/* feynman:/home/tapas/manuscript/dipole_pimc/
```

### Python install

```
Python has been installed as
  /usr/local/opt/python@3.10/bin/python3

Unversioned symlinks `python`, `python-config`, `pip` etc. pointing to
`python3`, `python3-config`, `pip3` etc., respectively, have been installed into
  /usr/local/opt/python@3.10/libexec/bin

You can install Python packages with
  /usr/local/opt/python@3.10/bin/pip3 install <package>
They will install into the site-package directory
  /usr/local/lib/python3.10/site-packages

tkinter is no longer included with this formula, but it is available separately:
  brew install python-tk@3.10

See: https://docs.brew.sh/Homebrew-and-Python

python@3.10 is keg-only, which means it was not symlinked into /usr/local,
because this is an alternate version of another formula.

If you need to have python@3.10 first in your PATH, run:
  echo 'export PATH="/usr/local/opt/python@3.10/bin:$PATH"' >> ~/.zshrc

For compilers to find python@3.10 you may need to set:
  export LDFLAGS="-L/usr/local/opt/python@3.10/lib"

For pkg-config to find python@3.10 you may need to set:
  export PKG_CONFIG_PATH="/usr/local/opt/python@3.10/lib/pkgconfig"
```

###
**PRELIMINARY**

```
Install Xcode Tools:		xcode-select —install
Install Homebrew:		ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

**CASK**
```
Install Cask			brew install cask
List apps:			brew search --casks
Search apps:			brew search (discord)
Install:			brew cask install (discord)
Update:				brew cask upgrade
Help:				brew cask help
```

**HTOP**
```
Install htop:			brew install htop
Run:				sudo htop
```

**SPEEDTEST**
```
Install Speedtest		brew install speedtest-cli
Run:				speedtest-cli
```

**YOUTUBE-DL**
```
Install youtube-dl:		brew install youtube-dl
Install ffmpeg:		        brew install youtube-dl ffmpeg
Download highest-res vid:	youtube-dl -f bestvideo+bestaudio ‘link’
Help:				youtube-dl --help
```

**IMAGEMAGICK**
```
Install ImageMagick:		brew install imagemagick
Add border (sample):		convert testing.png -border 1x1 -bordercolor black result.png
Resize (sample):		convert testing.png -resize 1920 (or x1080) example.png
Add effect (sample):		convert testing.png -charcoal 2 example.png
Change multiple (sample):	for file in *.png; do convert $file -resize 1920 small-$file; done
Help:				convert help
```

**ql plugins**

When you select a file on your Mac and hit space, Quick Look will bring up a preview image of the file you want to open. macOS Mojave greatly enhanced this feature, allowing you to even make markups and edits within Quick Look itself.

```
brew install qlcolorcode qlstephen qlmarkdown quicklook-json webpquicklook suspicious-package quicklookase qlvideo qlImageSize
```

**tldr**

If all you want to do is get a quick list of the available options for ls or the syntax for find, tldr is a priceless resource. It's like having your very own coding buddy sitting right next to you, translating the man command into friendlier terms.

```
brew install tldr
```

**archey**

**taskwarrior**

Command-line to-do list

```
brew install task
```


### Usefull MacOS commands 

- [x] How to Enable Single Application Mode in Mac OS X

```
defaults write com.apple.dock single-app -bool true && killall Dock
```

- [x] Turn Off Single App Mode on Mac

```
defaults write com.apple.dock single-app -bool false && killall Dock
```