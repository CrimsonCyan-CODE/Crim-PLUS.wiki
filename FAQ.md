# ❓ Crim+ FAQ

Common questions, troubleshooting tips, and answers for Crim+ developers.

## 🐛 Troubleshooting

### Why isn't my Rose Module loading?

Check that the module is installed correctly, that its name matches the one used in your `this script uses:` statement, and that the module is compatible with your Crim+ version.

### Why isn't my syntax being recognized?

Make sure you're using syntax supported by your installed Crim+ version. Newer language features may not work in older releases.

Also check indentation, punctuation, and block endings.

### Why does my program behave differently after updating?

New releases can introduce changes to language behavior, modules, and built-in functionality. Check the release notes for the version you're using.

### Why does `crim --explain` show different Python code than I expected?

The Python output is an explanation of supported Crim+ functionality, not necessarily a perfect translation. Some operations are approximations, and some features are represented only in Crim+.

## 🌹 Rose Modules

### Can I use multiple Rose Modules in one script?

Yes, provided the modules are compatible with your Crim+ version and each other.

### Why does a Rose Module work on one version but not another?

Modules may depend on language features or interpreter behavior introduced in particular releases. Check the module's compatibility requirements.

### Can I create my own Rose Modules?

Yes! Rose Modules use the `.rose` package format and can provide additional functionality for Crim+.

See [[Rose Modules]].

## ⚙️ Features

### Can Crim+ manipulate audio without changing its playback speed?

Crim+ supports audio manipulation features including pitch adjustment, speed changes, and reverse playback.

### Can I save information between program executions?

Yes! Crim+ supports persistent values through `remember`, `recall`, and `forget`.

### Can I see what my Crim+ code would look like in Python?

Yes! Use:

```bash
crim --explain "path/to/program.crim"
```

Keep in mind that some Python equivalents are approximations.

## 🖥️ Tools & Compatibility

### Why can't I access the Visual Terminal?

The Visual Terminal is exclusive to Crim+ versions beyond v1.8.0. Older versions do not include it.

### Why isn't the VS Code extension recognizing newer syntax?

Make sure your extension is updated. Older extension versions may not recognize syntax introduced in newer Crim+ releases.

### Does `crim update` update my interpreter?

The command is provided for updating Crim+. Check the update output to confirm whether an update was available and installed.

## 🆘 Still Having Problems?

If your issue isn't covered here, visit the [[Crim+ GitHub repository](https://github.com/CrimsonCyan-CODE/Crim-PLUS)](https://github.com/CrimsonCyan-CODE/Crim-PLUS) to report a bug or look for an existing issue.