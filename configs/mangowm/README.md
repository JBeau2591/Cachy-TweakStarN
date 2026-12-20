# Open Nemo with Super+E

Requires MangoWM and Nemo. Save a copy of your active keybindings file. In the file sourced by your MangoWM configuration, replace the existing Super+E binding with the line in [nemo.conf](nemo.conf). Avoid registering the same shortcut twice.

Reload with `mmsg dispatch reload_config` and press Super+E. A Nemo window should appear. This shortcut leaves MIME associations unchanged. To revert, restore your saved binding and reload again.
