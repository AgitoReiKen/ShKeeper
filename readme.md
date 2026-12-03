# Blender Add-on: ShKeeper

![Info](images/Info.png)

ShKeeper is a Blender add-on designed to simplify the management of shape keys and modifiers.

It allows you to apply modifiers while preserving shape keys, bake shape key animations into keyframes, and toggle shape key drivers.

## How to Install

1. Download the ZIP file from the [Releases page](https://github.com/agitoreiken/shkeeper/releases).
2. Open Blender and navigate to **Edit > Preferences > Add-ons**.
3. Click **Install...** and select `ShKeeper.zip`.
4. Enable the add-on.

## Features

### Apply Modifiers

Applies all modifiers to selected mesh objects, with the option to preserve shape keys.

- **Location:** Object > Apply > All Modifiers
- **How to Use:**
  1. Select the mesh objects.
  2. Navigate to `Object > Apply > All Modifiers`.
  3. Choose whether to apply all modifiers or preserve shape keys.
  4. Optionally, reset the armature pose.

### Bake Shape Key Animation

Bakes shape key animations into keyframes for selected mesh objects.

- **Location:** Object > Animation > Bake Shape Key Animation
- **How to Use:**
  1. Select mesh objects containing shape keys.
  2. Navigate to `Object > Animation > Bake Shape Key Animation`.
  3. Set the start and end frames.
  4. Execute the bake operation.

### Toggle Shape Key Drivers

Allows you to toggle, mute, or unmute shape key drivers on selected mesh objects.

- **Location:** Object > Animation > Toggle Shape Key Drivers
- **How to Use:**
  1. Select mesh objects containing shape keys.
  2. Navigate to `Object > Animation > Toggle Shape Key Drivers`.
  3. Choose an action: Toggle, Mute, or Unmute.
  4. Execute the operation.
