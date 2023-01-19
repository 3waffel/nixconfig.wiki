Set up the config on a fresh NixOS host

## Trivial method
1. Create the user

`useradd wafu`

2. Trust the user in `nix.conf`

`nix.conf` is usually in `/etc/nix/nix.conf`

`trusted-users = root wafu`

3. Enable the cache

Enable the cache to avoid building again

`cachix use 3waffel`

Notice if the change is made in `/etc/nix/nix.conf`

4. Start the building process

As the user `wafu`, under the directory of `nixconfig`, run `nixos-rebuild switch --flake ".#(hostname)" --use-remote-sudo`