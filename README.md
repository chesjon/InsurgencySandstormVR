# Insurgency: Sandstorm VR

A full 6DOF VR mod for **Insurgency: Sandstorm** powered by [UEVR](https://github.com/praydog/UEVR)—featuring physical reloading, body holsters, a tactical tablet, holographic palm map, true Picture-in-Picture scopes, hand-based world interactions, and built-in DLSS / FSR upscaling.

> **Customize Everything In-Game:** Open **VR SETTINGS** from the main menu or pause menu to remap buttons, enable thumbstick turning, tweak two-handed aiming, adjust upscaling, and more. This guide covers the **default controls**.

---

## Quick Install

1. **Install UEVR** (tested on UEVR nightly `4ee5c6b`).
2. **Import the release zip** in UEVR's frontend via **Import Config** *(or extract `InsurgencyClient-Win64-Shipping` into `%APPDATA%\UnrealVRMod\`)*.
3. **Disable Easy Anti-Cheat** using the 2-step rename below so UEVR can inject.
4. **Launch Insurgency: Sandstorm** from Steam, inject UEVR, and jump in.

> **Opening the Pause Menu:** Hold **Y** (left controller) for ~0.75 seconds. *(With Virtual Desktop / VDXR, the left menu button also works; SteamVR reserves that button for its dashboard.)*

---

## Launching Without EAC (Required)

Easy Anti-Cheat blocks UEVR from injecting into the game. To launch without EAC, open your game folder (**Steam → right-click Insurgency: Sandstorm → Manage → Browse local files**) and rename two files:

![Launching Without EAC](images/eac-setup.png)

1. **Rename** `InsurgencyEAC.exe` to something else as a backup (e.g., `InsurgencyEAC_backup.exe`).
2. **Rename** `Insurgency.exe` to `InsurgencyEAC.exe`.

You can now hit **Play** in Steam as normal and inject UEVR.

> **Note:** Launching without EAC is for **offline / local play and non-EAC community servers**—you cannot join official EAC-protected servers while EAC is disabled. To revert back for flat-screen online play, swap the two names back (or verify game files in Steam).

---

## Default Controls

![Default VR Controls](images/controls.png)

### Movement & Menus
| Action | Default Control |
| :--- | :--- |
| **Move** | Left Stick |
| **Sprint** *(toggle)* | **Left Stick Click** |
| **Crouch** *(toggle)* | **Right Stick Click** |
| **Slow Walk** | Hold **Left Trigger** *(while left hand holds gun)* |
| **Jump** | **A** |
| **Turn** | Physical turning *(enable Smooth or Snap Turn in **VR SETTINGS → CONTROLS**)* |
| **Pause Menu** | **Hold Y** (0.75s) *(can be turned off in **VR SETTINGS → CONTROLS**)* |
| **Menu Navigation** | Point either controller & pull **Trigger** to click, **Stick** to scroll |

### Combat & Weapons
| Action | Default Control |
| :--- | :--- |
| **Fire / Throw / Plant C4** | **Right Trigger** |
| **Hold Gun / Foregrip** | **Right Grip** / **Left Grip** |
| **Speed-Eject Mag** | **B** |
| **Toggle Light & Laser** | **B** *(or pick **Y** or **X** in **VR SETTINGS → CONTROLS**)* |
| **Grab Mag / Rack Handle / Load Shell** | **Left Trigger** *(at mag, belt, or handle)* |
| **Cycle Optic / Flip Magnifier** | Tap **Left Trigger** on optic *(or **Right Stick Click** if crouch is moved off it)* |
| **Switch Fire Mode** | Tap **X** *(or pick **D-Pad Up** in **VR SETTINGS → CONTROLS**: touch left thumbrest + push **Right Stick** up)* |
| **Attachment & NVG Interactions** | Hold **X + Left Trigger** *(at head or weapon attachment)* |

---

## Body & Gear Zones

![Body and Gear Zones](images/body-zones.png)

* **Primary & Secondary Holsters:** Reach to your **chest** (primary) or **right hip** (secondary) and squeeze **Right Grip** to draw. *(Want to move them? Toggle **Holster Editor** in **VR SETTINGS → BODY**, grab to reposition, and squeeze **Both Triggers** to save.)*
* **Backpack (Grenades, C4 & Detonators):** Reach over your **left shoulder** and hold **Left Grip** to open your gear panel. Reach into an item with your right hand and squeeze **Right Grip** to equip it.
* **Tactical Tablet:** Reach to your **left lower back** and hold **Left Grip**. Use it for the full map, scoreboard, chat, kill feed, and match status. Point & pull **Right Trigger** to interact (or touch it with an empty right hand). Tap **PIN** to float it in front of you hands-free.
* **Night Vision (NVG):** Bring your left hand to your head and press **X + Left Trigger**.
* **Glance Displays (No 2D HUD Needed):**
  * **Back of Left Hand:** Objective status & round timer.
  * **Back of Right Hand:** Magazine round count & spare mags.
  * **Left Palm Up** *(hand empty)*: Rotating holographic tactical map + live kill/objective feed.

---

## Weapon Handling

### Physical Reloading
Empty magazines and un-racked charging handles pulse with a subtle **amber highlight** so you always know the next step.

* **Rifles & Pistols:** Press **B** to drop the mag *(or pull it out with **Left Trigger**)* → grab a fresh mag from your **waist belt** with **Left Trigger** → push it into the magwell → pull the charging handle / slide if empty.
* **Pump Shotguns:** Hold with both hands and **pull/push the forend** along the barrel to pump. Grab shells from your **waist belt** with **Left Trigger** and push them into the loading port.

> Prefer classic arcade reloads? Turn off **Manual Magazine Reload** in **VR SETTINGS → WEAPONS** to reload with **B** (double-tap for speed reload).

### Optics, Attachments & Throwables
* **Dual-Mode Optics & Magnifiers:** Tap **Left Trigger** on the optic. You can also hold **X + Left Trigger** on an optic to **slide it along the rail**, **swing a magnifier**, or **twist a variable scope's zoom ring**.
* **Grenades (Overhand vs. Underhand):** Hold **Right Trigger** to pull the pin and see the trajectory arc. **Palm up** = underhand lob; **palm down/side** = overhand throw. Release to throw.
* **C4 / IEDs:** Aim at a surface until the plant ring appears, then hold **Right Trigger** to plant.

---

## World Interactions

Point an **empty hand** at interactable objects and **hold Grip**:

* **Doors:** Squeeze **Grip** to open or close.
* **Supply Crates:** Hold **Grip** until the ring turns blue and release early to **grab 1 magazine**, or keep holding for a **full resupply**.
* **Weapon Caches & Ground Pickups:** Hold **Grip** until the progress ring completes to rig a cache or swap weapons.

---

## Recommended Settings to Check Out

Open **VR SETTINGS** in-game to dial in your comfort and performance:

* **Thumbstick Turning** *(CONTROLS)* — Off by default; switch to **Smooth** or **Snap** turning if you play seated or forward-facing.
* **Two-Handed Aiming** *(WEAPONS)* — Off by default; enable **Follow Hands** or **Hold Grab Angle** with aim stabilization for two-handed rifle control.
* **Tuning Station** *(TOOLS, or tap **TUNE** on the Tablet)* — Live in-world editor for aligning VR gunstocks, grip angles, and flashlight beam settings.
* **Upscaling** *(GRAPHICS)* — Built-in **NVIDIA DLSS** (RTX) and **AMD FSR 3.1 / 4** (all GPUs). Requires UEVR's *Native Stereo Fix* to be **off**.
* **Scope Performance** *(WEAPONS → SCOPES)* — If magnified scopes dip your framerate, turn off **Scope Shadows** or set **Scope Update Rate** to **Half**.

---

## Credits

* Built on **UEVR** by praydog and contributors.
* Uses **NVIDIA DLSS** (Copyright © NVIDIA Corporation) and **AMD FidelityFX Super Resolution 3.1 / 4** (Copyright © Advanced Micro Devices, Inc.). See `THIRD_PARTY_NOTICES.txt` in the release package for full license details.
