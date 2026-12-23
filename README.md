# Gost-Animation

**bcf79 Official Cyber Security Lab | Ethical Hacking, Android Security, Termux, Linux, Python and Networking Projects.**

By **sm imran** ([@bcf79](https://github.com/bcf79)) | Powered by bcf79

- Telegram: https://t.me/bcf79
- Facebook: https://www.facebook.com/share/1LBZoh5Uwf/

---

## Gost Animation

A hacker-style theme for Termux, made by **@bcf79**:

- Banner with the name **SHAFIN KHAN** and an animated `Welcome to bcf79` line
- **Gost Animation**: a full-color skull that plays on every command, and keeps playing until long commands (like `pkg update`) finish
- Permission colors for files, folders and messages
- Hacker prompt and green-on-black color scheme

```
        ▄▄████████▄▄
      ▄██████████████▄   X 7 S H A F I N
     ██████████████████  G O S T
     ███▄██▄████▄██▄███
     ███▀██▀█▄▄█▀██▀███  PKG UPDATE
      ▀██ █ █ █ █ ██▀
        ▀▀████████▀▀
   [████████░░░░░░░░░░░░]
   Gost Animation | Powered by bcf79
```

## Files

| File | What it does |
|---|---|
| `bcf79.sh` | Installer. Run this one file and everything gets set up |
| `bcf79.py` | Banner, info box and the animated Welcome line |
| `gost_anim.sh` | Gost Animation and the permission colors |
| `README.md` | This guide |

## Install

Run these one by one in Termux:

```bash
pkg update -y && pkg install git -y
```
```bash
[git clone https://github.com/bcf79/Gost-Animation.git]
```
```bash
cd Gost-Animation
```
```bash
bash bcf79.sh
```

Then close Termux completely and open it again.

## Colors

- White = allowed, you can enter
- Red = denied, you cannot enter
- Yellow = no permission, you can do nothing
- Green = normal text

## Commands

| Command | What it does |
|---|---|
| `banner` | Shows the banner again |
| `cls` | Clears the screen and shows the banner |
| `x7legend` | Shows the color meanings |
| `x7off` / `x7on` | Turns the animation off / on |
| `gx <command>` | Runs any command with the animation |
| `ls` / `ll` | Lists files with permission colors |

## Update

```bash
cd Gost-Animation && git pull && bash bcf79.sh
```

---

Made by sm imran | Powered by bcf79
