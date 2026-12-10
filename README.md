# Cole's Corne

## ZMK Studio

The left half is configured for ZMK Studio over USB. The right half keeps its normal split firmware.

The firmware and build workflow are pinned to the existing urob fork revision. The display module uses `v0.3.0` to match its LVGL 8 graphics library; the display module's `main` branch requires newer firmware.

1. Download the `firmware` artifact from a successful GitHub Actions build of this configuration and unzip it.
2. Flash each half with its matching `.uf2` file. Connect that half over USB, enter its bootloader (usually by double-pressing reset), and copy the file to the bootloader drive.
3. Connect the left half with a USB data cable and open https://zmk.studio/ in Chrome or Edge.
4. Connect over USB and select the keyboard.
5. Hold the right middle thumb key (the symbols layer key between Space and Right Alt) and press the physical A key to unlock Studio.
6. Select a layer and key, change the binding, and save the changes in Studio.

Studio stores edits on the keyboard, not in this repository. Later changes to `config/corne.keymap` require **Restore Stock Settings** in Studio to replace the saved layout with the flashed layout. Keep the Studio unlock binding accessible when editing.

See the [ZMK Studio documentation](https://zmk.dev/docs/features/studio) for supported features and connection troubleshooting.
