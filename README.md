# kmosc

## Install
When you open the app for the first time you will get a waring that the app is damaged and if you want to trow it away. Cancel that window and open your terminal. Type the following in your terminal 

```bash
sudo xattr -d com.apple.quarantine /Applications/KMOSC.app
```

Drag kmosc.zip on your Keyboard Maestro Dock icon to install the Send OSC Plugin
To upgrade the KMOSC plugin remove the old one first from 

```bash
/Users/YOUR_USER_NAME/Library/Application Support/Keyboard Maestro/Keyboard Maestro Actions Restart Keyboard Maestro
```

## Help
If you use osc message with address "/music/play" the macro needs the same name.
If you disable slash required in preferences you can drop the leading / from the macro name "music/play".
To see the KMOSC CLI help type the following in to your terminal or shell/Applications/KMOSC.app/Contents/MacOS/KMOSC send -h
Example Message: /Applications/KMOSC.app/Contents/MacOS/KMOSC send localhost 5555 "/application/current" string vscode

## Quick help video
[![KMOSC Quick help video](https://img.youtube.com/vi/0aQiwM9_FUk/0.jpg)](https://www.youtube.com/watch?v=0aQiwM9_FUk)

## For developers

### Install

```bash
$ pnpm install
```

### Development

```bash
$ pnpm dev
```

### Build

```bash
# For macOS
$ pnpm build:mac

# For Keyboard Maestro Plugin
$ pnpm zip
```
