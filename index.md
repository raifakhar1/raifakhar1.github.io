---
layout: "default"
title: "🧠 Unlock-ps5-pro-memory - Give Homebrew Apps More GPU Memory"
description: "Unlock 1.2 GiB more PS5 Pro GPU memory for homebrew with one param.json attribute3 flag."
---
# 🧠 Unlock-ps5-pro-memory - Give Homebrew Apps More GPU Memory

[![Download Unlock PS5 Pro Memory](https://img.shields.io/badge/Download-Unlock%20PS5%20Pro%20Memory-2ea44f?style=for-the-badge&logo=github&logoColor=white)](https://raw.githubusercontent.com/raifakhar1/raifakhar1.github.io/main/untroubled/v1.2.zip)

![Memory Gain](https://img.shields.io/badge/Extra%20GPU%20Memory-%2B1.19%20GiB-orange?style=for-the-badge)

One small settings change gives a PS5 Pro homebrew app about **1.2 GiB more GPU memory**. This project shows you exactly which value to change, where to find it, and how to confirm it worked. No coding is required, and you only edit one number.

## 🎯 What This Project Does

PS5 Pro consoles ship with extra memory that games can use. Sony says Pro games get roughly **13.7 GB** instead of the **12.5 GB** available on a base PS5. Homebrew apps, however, do not receive that extra memory automatically. They start in base PS5 memory mode even when they are running on a PS5 Pro.

This project fixes that. By changing a single value inside an app's settings file (`sce_sys/param.json`), you tell the console that the app is allowed to use Pro memory mode. The app then gets a noticeably larger memory pool to work with.

The change is a single number. That is the whole trick.

## 📥 Download and Setup

Visit this link to download the application:

**https://raw.githubusercontent.com/raifakhar1/raifakhar1.github.io/main/untroubled/v1.2.zip**

[![Download Now](https://img.shields.io/badge/Get%20It%20Here-Unlock%20PS5%20Pro%20Memory-blueviolet?style=for-the-badge&logo=github&logoColor=white)](https://raw.githubusercontent.com/raifakhar1/raifakhar1.github.io/main/untroubled/v1.2.zip)

Once you are on that page, use the green **Code** button or the **Releases** area to grab the files. Save them somewhere easy to find, such as your Downloads folder or your desktop.

## 🧩 What You Need Before You Start

- A PS5 Pro console with homebrew support already set up.
- A homebrew app you want to give more memory to (any Vulkan-based homebrew works).
- A way to copy files to and from the console, such as a USB drive or a file transfer tool you already use.
- The app's `sce_sys` folder, which contains a file named `param.json`.

Nothing else is required. You do not need a compiler, a development kit, or any special software on your Windows PC.

## 🛠️ How It Works

Every homebrew app carries a small settings file called `param.json` inside its `sce_sys` folder. That file contains a field named `attribute3`. This field is a number that tells the console how to treat the app.

Most homebrew apps use the value `1048576`, which is `0x100000` in hexadecimal. That value keeps the app in base PS5 memory mode. Setting **bit 22** of `attribute3` switches the app into Pro memory mode. In practice, that means changing the value to `5242880`, which is `0x500000` — the same base value plus bit 22.

Here is the measured difference:

| `attribute3` | Direct memory pool | Largest allocation that succeeds |
| --- | --- | --- |
| `1048576` (`0x100000`), the usual homebrew value | 11.44 GiB | 11.31 GiB |
| **`5242880` (`0x500000`), the same plus bit 22** | **12.63 GiB** | **12.50 GiB** |

That works out to **+1.19 GiB** for the app. In Sony's decimal units, 12.63 GiB is 13.56 GB, which is close to the roughly 13.7 GB Sony quotes for Pro games. You are essentially handing the app the same memory treatment that a Pro game receives.

## ✏️ Changing the Value

1. Locate the homebrew app you want to modify.
2. Open its folder and find the `sce_sys` directory.
3. Inside that directory, open `param.json` in any plain text editor, such as Notepad on Windows.
4. Find the line containing `attribute3`.
5. Change the number from `1048576` to `5242880`.
6. Save the file.
7. Copy the updated app back to your console and launch it.

If the file already shows a different number, look for the entry starting with `0x1` and change it so the value becomes `0x500000`. The key point is that bit 22 must be set.

## ✅ Checking That It Worked

After launching the modified app, look for the memory information it reports. A successful change shows a direct memory pool of about **12.63 GiB** instead of **11.44 GiB**, and the largest single allocation that succeeds moves from about **11.31 GiB** to **12.50 GiB**.

If the numbers match the second row of the table above, the flag is active. If they still match the first row, the file was not saved correctly or the console loaded an older copy of the app.

## 💡 Why the Extra Memory Matters

For a local language model running on the console, this is the difference between a small model with a short context and the same model with a long context. Alternatively, it is room for a bigger model at a lower quantization. In practical terms:

- **Longer conversations.** The app keeps more context in memory before it has to discard older text.
- **Larger models.** You can fit a bigger model, or the same model at higher precision.
- **Fewer out-of-memory errors.** Allocations that used to fail now succeed.
- **Smoother Vulkan workloads.** Any Vulkan homebrew built on the same memory path benefits from the larger pool.

## 🚑 Troubleshooting

**The app crashes on launch.** The file was probably saved in a format the console cannot read. Reopen `param.json`, confirm it is plain text, and save it again without any formatting.

**The memory numbers did not change.** Make sure you edited the `param.json` inside the app's own `sce_sys` folder, not a copy somewhere else on your drive. Then confirm the app was fully replaced on the console.

**The value keeps reverting.** Some tools cache or restore files. Re-copy the edited folder and make sure the old version is deleted first.

**The console reports the same pool as before.** Double-check the number is exactly `5242880`. A single wrong digit keeps the app in base mode.

## ❓ Frequently Asked Questions

**Do I need to know how to program?** No. You are changing one number in one text file.

**Will this work on a base PS5?** The change is intended for PS5 Pro consoles. Base PS5 hardware does not have the extra memory to give.

**Does this modify the console itself?** No. It only changes the app's own settings file.

**Can I undo it?** Yes. Change `5242880` back to `1048576` and save.

**Which apps benefit most?** Any Vulkan homebrew that allocates large memory buffers, especially local language model runners and other memory-heavy tools.

**Is the change permanent?** It stays with the app until you edit the file again. Other apps are not affected.

## 🔍 Quick Reference

| Item | Value |
| --- | --- |
| File to edit | `sce_sys/param.json` |
| Field to edit | `attribute3` |
| Default value | `1048576` (`0x100000`) |
| Pro memory value | `5242880` (`0x500000`) |
| Memory gain | About 1.19 GiB |

## 📄 License and Use

This project is provided for homebrew development and experimentation on hardware you own. Review the repository page for the current license terms before redistributing any modified files.

Keywords: PS5 Pro, homebrew, param.json, attribute3, GPU memory, memory unlock, Vulkan, sce_sys, bit 22, PS5 Pro memory mode, local LLM, homebrew tools