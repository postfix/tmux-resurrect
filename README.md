# Tmux Resurrect

## About this fork

This is `postfix/tmux-resurrect`, a fork of [tmux-plugins/tmux-resurrect](https://github.com/tmux-plugins/tmux-resurrect). It changes how save and restore pick the tmux client they act on. Everything else is upstream code.

### What is changed

- `f40133e`: a new `real_client` helper in `scripts/helpers.sh` names the most recently active client that is not a control-mode client. `switch-client` in `save.sh`, `restore.sh` and `process_restore_helpers.sh` passes it with `-c`. When no such client is attached, the commands run as upstream runs them.
- `d8f5678`: the two `display` calls that read the client's state (`dump_state` in `save.sh`, `handle_session_0` in `restore.sh`) pass that client with `-t` instead of `-c`. With `-c`, tmux only uses the client to show the result and still expands the format against its own choice of client.

### Why

Some tools attach control-mode clients (`tmux -C`): [litty](https://github.com/postfix/litty), the iTerm2 tmux integration, and scripts that drive tmux this way. Upstream runs `switch-client` and `display` without naming a client, so tmux may pick a control client. Then:

- restore can move the control client instead of your terminal, or kill session 0 while your terminal is still on it;
- save can record the control client's session as your current session.

### Install

With [tpm](https://github.com/tmux-plugins/tpm), replace the upstream line in your tmux config:

```text
set -g @plugin 'postfix/tmux-resurrect'
```

Then press `prefix + I`. Without tpm, clone the fork into the plugin folder:

```sh
git clone https://github.com/postfix/tmux-resurrect ~/.tmux/plugins/tmux-resurrect
```

Then add this line to `~/.tmux.conf`, after any `set -g @resurrect-...` options, so tmux loads the plugin:

```text
run-shell ~/.tmux/plugins/tmux-resurrect/resurrect.tmux
```

Reload the config with `tmux source-file ~/.tmux.conf`, or restart the tmux server.

### How the fork follows upstream

Upstream changes are merged into this fork, and the two commits above stay on top. This fork is the only place these changes live. To see them as a diff against upstream, open https://github.com/tmux-plugins/tmux-resurrect/compare/master...postfix:tmux-resurrect:master?expand=1 — or, in a clone, `git remote add upstream https://github.com/tmux-plugins/tmux-resurrect.git && git fetch upstream && git diff upstream/master...master`.

### How it was tested

On a private tmux 3.5a server with litty attached (one control client per session) and one real terminal client:

- save records the terminal's current and last session, also when a litty control client on another session is the most recently active client;
- restore keeps the terminal on the right session, and session 0 is not killed under it;
- tmux-continuum's auto-save writes new save files, and its restore on server start works with litty on and off.

Before `d8f5678` (with `-c`), the same test failed: after restore the terminal client was gone. Upstream itself was not run in this test.

---

[![Build Status](https://travis-ci.org/tmux-plugins/tmux-resurrect.svg?branch=master)](https://travis-ci.org/tmux-plugins/tmux-resurrect)

Restore `tmux` environment after system restart.

Tmux is great, except when you have to restart the computer. You lose all the
running programs, working directories, pane layouts etc.
There are helpful management tools out there, but they require initial
configuration and continuous updates as your workflow evolves or you start new
projects.

`tmux-resurrect` saves all the little details from your tmux environment so it
can be completely restored after a system restart (or when you feel like it).
No configuration is required. You should feel like you never quit tmux.

It even (optionally)
[restores vim and neovim sessions](docs/restoring_vim_and_neovim_sessions.md)!

Automatic restoring and continuous saving of tmux env is also possible with
[tmux-continuum](https://github.com/tmux-plugins/tmux-continuum) plugin.

### Screencast

[![screencast screenshot](/video/screencast_img.png)](https://vimeo.com/104763018)

### Key bindings

- `prefix + Ctrl-s` - save
- `prefix + Ctrl-r` - restore

### About

This plugin goes to great lengths to save and restore all the details from your
`tmux` environment. Here's what's been taken care of:

- all sessions, windows, panes and their order
- current working directory for each pane
- **exact pane layouts** within windows (even when zoomed)
- active and alternative session
- active and alternative window for each session
- windows with focus
- active pane for each window
- "grouped sessions" (useful feature when using tmux with multiple monitors)
- programs running within a pane! More details in the
  [restoring programs doc](docs/restoring_programs.md).

Optional:

- [restoring vim and neovim sessions](docs/restoring_vim_and_neovim_sessions.md)
- [restoring pane contents](docs/restoring_pane_contents.md)
- [restoring a previously saved environment](docs/restoring_previously_saved_environment.md)

Requirements / dependencies: `tmux 1.9` or higher, `bash`.

Tested and working on Linux, OSX and Cygwin.

`tmux-resurrect` is idempotent! It will not try to restore panes or windows that
already exist.<br/>
The single exception to this is when tmux is started with only 1 pane in order
to restore previous tmux env. Only in this case will this single pane be
overwritten.

### Installation with [Tmux Plugin Manager](https://github.com/tmux-plugins/tpm) (recommended)

Add plugin to the list of TPM plugins in `.tmux.conf`:

    set -g @plugin 'tmux-plugins/tmux-resurrect'

Hit `prefix + I` to fetch the plugin and source it. You should now be able to
use the plugin.

### Manual Installation

Clone the repo:

    $ git clone https://github.com/tmux-plugins/tmux-resurrect ~/clone/path

Add this line to the bottom of `.tmux.conf`:

    run-shell ~/clone/path/resurrect.tmux

Reload TMUX environment with: `$ tmux source-file ~/.tmux.conf`.
You should now be able to use the plugin.

### Docs

- [Guide for migrating from tmuxinator](docs/migrating_from_tmuxinator.md)

**Configuration**

- [Changing the default key bindings](docs/custom_key_bindings.md).
- [Setting up hooks on save & restore](docs/hooks.md).
- Only a conservative list of programs is restored by default:<br/>
  `vi vim nvim emacs man less more tail top htop irssi weechat mutt`.<br/>
  [Restoring programs doc](docs/restoring_programs.md) explains how to restore
  additional programs.
- [Change a directory](docs/save_dir.md) where `tmux-resurrect` saves tmux
  environment.

**Optional features**

- [Restoring vim and neovim sessions](docs/restoring_vim_and_neovim_sessions.md)
  is nice if you're a vim/neovim user.
- [Restoring pane contents](docs/restoring_pane_contents.md) feature.

### Other goodies

- [tmux-copycat](https://github.com/tmux-plugins/tmux-copycat) - a plugin for
  regex searches in tmux and fast match selection
- [tmux-yank](https://github.com/tmux-plugins/tmux-yank) - enables copying
  highlighted text to system clipboard
- [tmux-open](https://github.com/tmux-plugins/tmux-open) - a plugin for quickly
  opening highlighted file or a url
- [tmux-continuum](https://github.com/tmux-plugins/tmux-continuum) - automatic
  restoring and continuous saving of tmux env

### Reporting bugs and contributing

Both contributing and bug reports are welcome. Please check out
[contributing guidelines](CONTRIBUTING.md).

### Credits

[Mislav Marohnić](https://github.com/mislav) - the idea for the plugin came from his
[tmux-session script](https://github.com/mislav/dotfiles/blob/2036b5e03fb430bbcbc340689d63328abaa28876/bin/tmux-session).

### License
[MIT](LICENSE.md)
