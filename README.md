# MacOs_Setup
This a repo to setup macos for beginners and developers

# homebrew setup:
## Install dependencies:
`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
## Add to the path:
`
 echo >> /Users/pika67/.zprofile
 echo 'eval "$(/opt/homebrew/bin/brew shellenv zsh)"' >> /Users/pika67/.zprofile
 eval "$(/opt/homebrew/bin/brew shellenv zsh)"`
