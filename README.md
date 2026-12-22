# mac-setup

Everything needed to bring a fresh Mac to a working state, with no secrets in it.

```
mac-setup/
├── zshrc                  generic zsh configuration (oh-my-zsh, rbenv, nvm, postgres, ...)
├── zshrc.local.example    template for ~/.zshrc.local (tokens, work aliases): never any values
├── Brewfile               command-line tools and applications (casks)
├── terminal/              Terminal.app profile (colors, font), one exported .terminal file
└── install.sh             Homebrew, brew bundle, nvm and Node, oh-my-zsh, links, Terminal profile (--dry-run available)
```

## On a fresh Mac

In this order: Xcode CLT, Homebrew, `gh`, login, then clone.

```bash
xcode-select --install                        # wait for the installer to finish
# Homebrew: official installer at https://brew.sh
brew install gh
gh auth login --git-protocol ssh --web        # generates and uploads the SSH key
gh repo clone charleshsb/mac-setup ~/Code/mac-setup
cd ~/Code/mac-setup
./install.sh --dry-run
./install.sh
gh auth status                                # check
```

`install.sh` runs the `gh` login again if it is missing, and asks for git `user.name` /
`user.email` when they are absent from the global config (nothing is overwritten, no default
value lives in this repository).

Then: fill in `~/.zshrc.local` (template in `zshrc.local.example`). To set up the Claude Code
environment, clone [ai-harness](https://github.com/charleshsb/ai-harness) and run its installer:

```bash
gh repo clone charleshsb/ai-harness ~/Code/ai-harness
~/Code/ai-harness/adapters/claude/install.sh --dry-run
~/Code/ai-harness/adapters/claude/install.sh
```

## Terminal profile

`zshrc` only sets the prompt (`ZSH_THEME`). The look of Terminal.app (colors, font, window size)
is a profile kept in `~/Library/Preferences/com.apple.Terminal.plist`, outside this repository.
It is versioned as `terminal/mac-setup.terminal`. To update it after changing the profile:

1. Terminal > Settings > Profiles, select `mac-setup`.
2. The `…` menu under the list > Export, overwrite `terminal/mac-setup.terminal`.
3. Commit the file.

Keep a name macOS does not ship: with a built-in one (`Pro`, `Basic`, ...), `install.sh` would find
the stock profile on a fresh Mac and take it for this one.

`install.sh` imports it and makes it the default and startup profile (Terminal opens one
window with it). Keep a single `.terminal` file in `terminal/`.

## Golden rule: secrets

`zshrc` is versioned, so it holds **no sensitive value**: no token, no key, no cloud project id,
no employer or colleague name. All of that goes in `~/.zshrc.local`, ignored by git
(`.gitignore`). Those values can be regenerated or looked up at their source: nothing to back up here.

## By hand

Not covered by the script: the Google Cloud SDK (`~/google-cloud-sdk`), `bun`.
