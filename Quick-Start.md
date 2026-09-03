# Quick Start

Phototizer is distributed as source. You clone it and build it yourself — no App Store step, no TestFlight invitation.

## What you need

- A Mac running Xcode 26 or later
- An iPhone or iPad running iOS 16.0 or later
- A free Apple ID (a paid developer account is not required to run it on your own device)

## Clone it from inside Xcode

1. Open **Xcode**. The Welcome window appears.
2. Choose **Clone Git Repository**.
3. Paste this URL into the search field:

   ```
   https://github.com/fluhartyml/Phototizer.git
   ```

4. Click **Clone**, and pick where to put it.

Xcode opens the project when the clone finishes.

## Set your own signing

The project ships with the original developer's team, which is not yours.

1. Select the **Phototizer** project in the navigator.
2. Select the **Phototizer** target.
3. Open **Signing & Capabilities**.
4. Set **Team** to your own Apple ID.
5. Change the **Bundle Identifier** to something of your own, for example `com.yourname.Phototizer`. Bundle identifiers must be unique across the App Store, so the original will not work for you.

## Run it on your device

The simulator has no camera, so **Phototizer cannot scan in the simulator**. It has to go on real hardware to do anything at all.

1. Connect your iPhone or iPad by cable.
2. Choose it from the run destination menu at the top of the Xcode window.
3. Press **Run**.

The first launch on a device signed with a free Apple ID asks you to trust the developer profile. On the device, go to **Settings → General → VPN & Device Management**, and trust it.

## First run

The app asks for two permissions the first time:

- **Camera** — to photograph each print.
- **Add to Photos** — to write the scans. This is add-only. The app cannot read your library.

Grant both, and the Scan Photos button is live.
