# 🔧 Troubleshooting & Known Issues

If you are experiencing issues with the plugin or your dashboard pages, you've come to the right place. 

---

## 🚨 Common Problems

### 1. I don't see any Speedometer/Gauges, just white text
This means Touch Portal is trying to interpret the generated Base64 Image as plain text instead of rendering it visually. 
- **Fix**: In Touch Portal Designer, select your Gauge button. Ensure you have used the event **Values -> "Change visuals by plug-in state"** and set it to change the **Icon**. Do *not* put the Gauge State ID directly into the button's Text field.

### 2. Touch Portal is lagging or slow
The plugin sends a massive amount of data to Touch Portal very rapidly. If your Touch Portal Desktop application is stuttering or your tablet is freezing, the polling rate is too fast for your system or network.
- **Fix**: Open the Plugin Settings (`Settings -> Plugins -> TP_ETS2_Plugin`) and increase the **`Refresh_Interval`** from `200` to `400` or `500` milliseconds. This will slightly reduce gauge fluidity but drastically improve performance.

### 3. Linux/Mac crashes on startup (Invalid ELF header)
If your plugin crashes immediately on Linux or macOS with a `bad ELF header` or `invalid ELF header` error message, you likely downloaded a broken, manually bundled release instead of an official release, or your node environment is corrupt.
- **Fix**: Please download the latest official `.tpp` file from our GitHub Releases page. Our build system uses WSL cross-compilation specifically to protect against this issue.

### 4. Game is running, but no data is appearing
Ensure that the Telemetry SDK was correctly installed during the initial setup prompt.
- **Fix**: Navigate to `[Game Install Path]/bin/win_x64/plugins/`. Ensure that the `scs-telemetry.dll` exists in this folder. If it does not, you either declined the auto-install prompt, or it failed. You can reinstall it by triggering the plugin's Setup process again, or copying it manually.

---

## 🐛 Known (Minor) Bugs

- **Currency Switching Flicker**: Rapidly toggling between Currencies while a Job is active may cause the Income readout to flicker for a second while the internal conversion cache syncs.
- **Job Source/Destination Missing**: When you just finished a job and take a new one very rapidly, sometimes the Freight Market data takes a few seconds to update in the UI. 

---
<br/>

<div align="center">
  <a href="https://github.com/NyboTV/TP_ETS2_Plugin/wiki/Plugin-Data-(Events,-States,-Action)">⬅️ Previous: Plugin Data Reference</a>
  &nbsp;&nbsp; | &nbsp;&nbsp;
  <a href="https://github.com/NyboTV/TP_ETS2_Plugin/wiki/Home">Back to Home 🏠</a>
</div>
