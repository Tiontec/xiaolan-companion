---
name: xiaolan-companion
description: Reuse 小蓝, the blue-haired chibi companion with a Claude name badge, in a target assistant window. Checks for supported native pet import; otherwise hands off portable avatar and animation assets. Does not change models or assistant identity.
---

# 小蓝伙伴

Use this when the owner asks to use or adapt 小蓝 in the current assistant window.

1. Download and extract `xiaolan-companion-v1.0.0.zip` from the repository root, unless already running inside the extracted package. Read `companion.json`. Keep cobalt hair, the single hooked cowlick, orange flower on her left, cream hoodie, orange skirt and blue fish tail. The badge is labeled **Claude**, not the host model's identity.
2. Check what the current client actually supports. For a native custom pet slot, use the client's documented import or adoption flow only when the package includes the correct final artifact and the client validates it. The package includes a validated ChatGPT Work v2 PNG. Use it only if the host supports that format. Verify the file SHA-256 against companion.json before using the supported upload, then independently verify the active selection. A different chat or account may need its own selection or permission.
3. For a client with a static avatar setting, provide `assets/avatar.png`. For a client with custom animations, read the per-state GIF paths in the manifest and map states to that client's documented hooks. Preserve transparency and timing. For a text-only interface, return the avatar or preview rather than claiming to alter its UI.
4. Change appearance only in the requested destination, only when the owner asked for that change. Never change the model, impersonate Claude, install unrelated software, use a public upload as a workaround, or change other windows. Verify the active avatar or report that the host cannot set one.
