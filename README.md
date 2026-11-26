# ⚡ Flashy

**Check your flash drive's health, speed, life span and real capacity — in one click.**

![Flashy main window](screenshot.png)

Flashy is a free Windows tool for USB flash drives, SD / microSD cards, SSDs and hard drives.
It tells you in plain words whether a drive is healthy, how fast it really is, and whether it's a **fake** that holds less than it claims.

## Download

👉 **[Download Flashy.exe from the latest release](../../releases/latest)**

No installation needed — just download and double-click. Works on Windows 10 and 11 (64-bit).

> Windows SmartScreen may warn about an unrecognized app the first time. Click **More info → Run anyway**.

## What it checks

| | |
|---|---|
| ♥ **Health** | A score out of 100 combining Windows' disk health, SMART failure prediction (when available), read/write errors and how the drive behaves during the test. |
| » **Speed** | Real read and write speed with the Windows cache turned off, plus small-file (random 4 KB) speed and the SD speed class the drive meets. |
| ◷ **Life span** | Estimated years of remaining life with normal use. |
| ▣ **Real capacity** | Proves the drive really stores as much as it claims — catches fake "1 TB" flash drives. |
| ▦ **Block size** | Allocation unit (cluster), logical and physical sector size, partition alignment. |

## How to use

1. Plug in your drive and open Flashy.
2. Pick the drive from the list.
3. Press **Quick Check** (about 20 seconds) — health, speed and life span.
4. Or press **Full Check** — also verifies the real capacity by filling the free space with test data and reading it back. This can take a while on big or slow drives.
5. Press **Show details** for the speed graph and a full technical report you can save or copy.

**Your files are never changed.** Flashy only writes its own temporary test files into free space and deletes them when it's done.

Tip: use **Run as administrator** to also read SMART and wear data on drives that support it.

## Command line

```
Flashy.exe --quick E: report.txt
Flashy.exe --full  E: report.txt
```

## License

Flashy is free to download and use. The program is closed source — see [LICENSE](LICENSE).
