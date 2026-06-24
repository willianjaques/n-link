# N-Link

Free, cross-platform, CX-II compatible computer linking program for the TI-Nspire.

For original usage instructions, see https://lights0123.com/n-link/

## Linux / Arch Linux build notes

This fork includes fixes to make N-Link build and run on a modern Linux system, with special focus on Arch Linux.

### What was fixed

- Updated Rust dependencies related to OpenSSL, `native-tls`, `libnspire`, `rusb`, and `libusb`.
- Fixed the Vue frontend build on modern Node.js by using `NODE_OPTIONS=--openssl-legacy-provider`.
- Added a standalone CLI binary named `nlink-cli`.
- Added CLI file deletion commands:
  - `rm`
  - `delete`
- Made the GUI calculator information panel more robust when device info fields are missing or serialized differently.
- Verified support for listing, uploading, downloading, creating directories, removing directories, and deleting files on a TI-Nspire CX II.
- Verified the GUI on KDE Plasma with a local `.desktop` launcher.

## CLI build

From the repository root:

    cargo build \
      --manifest-path desktop/src-tauri/Cargo.toml \
      --release \
      --no-default-features \
      --bin nlink-cli

Or from the Rust project directory:

    cd desktop/src-tauri
    cargo build --release --no-default-features --bin nlink-cli

The resulting binary will be available at:

    desktop/src-tauri/target/release/nlink-cli

## Install CLI locally

    install -Dm755 \
      desktop/src-tauri/target/release/nlink-cli \
      ~/.local/bin/nlink-cli

Make sure ~/.local/bin is in your PATH:

    export PATH="$HOME/.local/bin:$PATH"

For Zsh, this can be added permanently with:

    echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
    source ~/.zshrc

## CLI usage examples

List calculator root directory:

    nlink-cli ls /

Upload a file to the calculator:

    nlink-cli upload ./example.tns /

Download a file from the calculator:

    nlink-cli download /example.tns /tmp

Create a directory:

    nlink-cli mkdir /MyFolder

Remove an empty directory:

    nlink-cli rmdir /MyFolder

Delete a file:

    nlink-cli rm /example.tns

The delete command is also available as an alias:

    nlink-cli delete /example.tns

## GUI build

Build the frontend first:

    yarn install
    yarn workspace desktop build

Then build the Tauri desktop binary:

    cd desktop/src-tauri
    cargo build --release --bin n-link

Run the GUI:

    ./target/release/n-link

## Install GUI locally

To make the GUI available as a terminal command:

    install -Dm755 \
      /opt/n-link/desktop/src-tauri/target/release/n-link \
      ~/.local/bin/n-link-gui

Then run:

    n-link-gui

## KDE Plasma launcher

Create a local desktop entry:

    mkdir -p ~/.local/share/applications

    cat > ~/.local/share/applications/n-link.desktop <<'DESKTOP'
    [Desktop Entry]
    Type=Application
    Name=N-Link
    Comment=TI-Nspire file transfer utility
    Exec=/opt/n-link/desktop/src-tauri/target/release/n-link
    Terminal=false
    Categories=Utility;Education;
    StartupNotify=true
    DESKTOP

Refresh the KDE application cache:

    kbuildsycoca6 2>/dev/null || kbuildsycoca5 2>/dev/null || true

After this, N-Link should appear in the KDE application launcher/search.
