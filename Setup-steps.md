Set up the config on a fresh NixOS host

## Trivial method
### Create the user

`useradd wafu`

### Trust the user in `nix.conf`

`nix.conf` is usually in `/etc/nix/nix.conf`

```diff
- trusted-users = root
+ trusted-users = root wafu
```

### Enable the cache

Enable the cache to avoid building again

If cachix is installed, just run `cachix use 3waffel`

Notice if the change is made in `/etc/nix/nix.conf`

### Start the building process

As the user `wafu`, under the directory of `nixconfig`, run `nixos-rebuild switch --flake ".#(hostname)" --use-remote-sudo`

If using `sops-nix`, make sure the keys are under proper directory.