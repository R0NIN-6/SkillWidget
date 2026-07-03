## Custom Skill Widget Plugin

`CustomSkillWidget` provides a configurable Unreal Engine skill-check widget. The default mode is **Hold and Release**: hold the configured input action to move the cursor, then release inside the target zone to receive a `Perfect`, `Average`, or `Fail` result.

### Setup

1. Enable the `CustomSkillWidget` plugin.
2. Add `USkillWidgetComponent` to your player character, pawn, or player controller.
![Plugin setup](/Images/Components1.png)
3. Assign your Enhanced Input action to `IA_SkillWidget` on the component.
![Plugin setup](/Images/Components2.png)
4. Make sure the input action is included in a mapping context that is added to the local player.
![Plugin setup](/Images/IMC1.png)
5. Optionally assign a custom `SkillWidgetClass`; if left blank, the plugin uses the built-in C++ fallback widget.

### Default Configuration

Default values are configured in **Project Settings > Custom Skill Widget**.
![Project Settings](ProjectSettings.png)
The default config controls:

- Total duration
- Perfect and average timing windows
- Widget colors
- Screen position
- Cursor start side
- Moving perfect-zone difficulty
- Perfect-result flash behavior
- Debug result messages

### Per-Use Configuration

Create a `SkillWidgetDataAsset` to define an individual skill-check configuration. Assign the data asset to `SkillWidgetDataAsset` on `USkillWidgetComponent` to override the project default config for that component.

### Result Handling

Bind to `OnSkillWidgetFinished` on `USkillWidgetComponent` to receive the final result:

- `Perfect`
- `Average`
- `Fail`

Enable `Debug Result` in the plugin settings to print the result on screen during testing.

### Current Interaction Mode

Only **Hold and Release** is exposed for normal use right now. Other interaction types exist internally but are not currently exposed for configuration.