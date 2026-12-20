# Brutal Awake

I’d leave a coding agent running on my laptop, walk away and come back to find Windows had gone to sleep halfway through. I got tired of changing my power settings every time, so I made a switch.

<p>
  <img src="docs/native-on.png" width="260" alt="Brutal Awake with the switch on and the status AWAKE">
  <img src="docs/native-off.png" width="260" alt="Brutal Awake with the switch off and the status ASLEEP">
</p>

Open the app and it starts in **AWAKE**. You can minimize it and your PC and display will stay awake while you’re away.

Flip the switch to **ASLEEP** to let Windows use its usual timeouts again. Your PC won’t go to sleep the moment you click it. Close the window or press Esc to quit completely.

I wrote this version in Rust. It uses [a Windows API](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-setthreadexecutionstate) to keep the system and display awake without editing your power plan. Closing the lid or choosing Sleep still works the way you set it up in Windows.

## Run it on Windows

The [v1.0.0 download](https://github.com/vishalx0707/brutal-awake/releases/tag/v1.0.0) is the older app. It changes power settings, including what happens when you close the lid. **Build from source for the version pictured above.**

You’ll need [Rust for Windows](https://rustup.rs/) with the MSVC toolchain and [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) with **Desktop development with C++**. Run these commands in PowerShell.

```powershell
git clone https://github.com/vishalx0707/brutal-awake.git
cd brutal-awake
.\build.ps1
.\dist\BrutalAwake.exe
```

You can move `BrutalAwake.exe` anywhere. It runs on its own without an installer or administrator access.

<details>
<summary>Replacing an older copy</summary>

Close the old app normally first so it can restore your power settings. If it crashed earlier, check Windows Power Options for any changes it left behind.

If your shortcut points to `%LOCALAPPDATA%\Brutal Awake\brutal-awake.exe`, replace that file with the new build and keep the hyphen in the filename so the shortcut still works.

</details>

## Working on the code

The window, switch and keep-awake request are all in [src/main.rs](src/main.rs). If you change anything, build the app first, close any running copies and run these checks on Windows.

```powershell
cargo test --release --locked
.\tests\smoke.ps1
```

The Rust test checks the flags Windows receives. The smoke test opens the app, flips the switch 500 times and checks that the power plan stays the same. It also checks keyboard input, resizing, minimizing, idle resource use and clean exit. It overwrites the screenshots and [measurements](docs/verification.json) in `docs\`.

[What changed in v2](CHANGES.md)

## License

You can use, change and share the code under the [MIT License](LICENSE). Keep the copyright and license notice with any copies you distribute.
