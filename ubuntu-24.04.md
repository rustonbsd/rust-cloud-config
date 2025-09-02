# Ubuntu 24.04 Cloud Config

Example:
- Repo = [iroh-lan](https://github.com/rustonbsd/iroh-lan)
- Branch = dev-tunnel-rewrite


```
#cloud-config
package_update: true
package_upgrade: false
packages:
  - build-essential
  - pkg-config
  - libssl-dev
  - curl
  - git
  - clang
  - cmake

write_files:
  - path: /etc/profile.d/cargo_path.sh
    permissions: '0644'
    content: |
      if [ -f "$HOME/.cargo/env" ]; then
        . "$HOME/.cargo/env"
      fi

runcmd:
  # Install Rust toolchain for root and add common components
  - curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
  - /bin/bash -lc "source /root/.cargo/env && rustup component add rustfmt clippy"

  # Clone repo into /root/iroh-lan and checkout target branch
  - /bin/bash -lc "test -d /root/iroh-lan || git clone https://github.com/rustonbsd/iroh-lan.git /root/iroh-lan"
  - /bin/bash -lc "cd /root/iroh-lan && git fetch --all --tags && git checkout dev-tunnel-rewrite && git pull --ff-only origin dev-tunnel-rewrite"

  # Build the creator example (debug by default)
  - /bin/bash -lc "source /root/.cargo/env && cd /root/iroh-lan && cargo build --example creator"
```
