#### Getting Started with Android Physical Devices

We support physical Android devices like Google Pixel, Samsung, Xiaomi, Huawei, etc running with this MCP. 
This means that you can control an Android device by prompting the agent to take action on your behalf, like launching the YouTube app.

#### Prerequisites

You may use the MCP server on either MacOS, Linux and Windows. The only requirements are:

- Android Platform Tools ([download](https://developer.android.com/tools/releases/platform-tools#downloads))
  - Make sure $ANDROID_HOME is set properly (alt, see providing path)
- Developer Mode is enabled on your physical device.[More here.](https://developer.android.com/studio/debug/dev-options)
- [USB Debugging enabled](https://developer.android.com/studio/debug/dev-options#Enable-debugging)
- Physical device connected to your machine with USB data transfer mode.
<img width="474" alt="image" src="https://github.com/user-attachments/assets/efc0ca32-66d3-4d36-8a8d-8556a2016c50" />

#### Troubleshooting

- Make sure `$ANDROID_HOME/platform-tools/adb devices` shows at least one device.
