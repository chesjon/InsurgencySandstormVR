# Insurgency: Sandstorm VR

A full 6DOF VR mod for **Insurgency: Sandstorm** powered by [UEVR](https://github.com/praydog/UEVR)—featuring physical reloading, body holsters, a tactical tablet, holographic palm map, true Picture-in-Picture scopes, hand-based world interactions, and built-in DLSS / FSR upscaling.

> **Customize In-Game:** Open **VR SETTINGS** from the main menu or pause menu to remap bindings, enable thumbstick turning, tweak two-handed aiming, adjust upscaling, and more. This guide covers the **default controls**.

---

## Quick Install

1. **Install UEVR** (tested on UEVR nightly `4ee5c6b`).
2. **Import the release zip** in UEVR's frontend via **Import Config**.
3. **Disable Easy Anti-Cheat** using the 2-step rename below so UEVR can inject.
4. **Launch Insurgency: Sandstorm** from Steam, inject UEVR, and jump in.

> **Opening the Pause Menu:** Hold **Y** (left controller) for ~0.75 seconds.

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
| **Turn** | Physical turning |
| **Pause Menu** | Hold **Y** (0.75s) |
| **Menu Navigation** | Point either controller & pull **Trigger** to click, **Stick** to scroll |

### Combat & Weapons
| Action | Default Control |
| :--- | :--- |
| **Fire / Throw / Plant C4** | **Right Trigger** |
| **Hold Gun / Foregrip** | **Right Grip** / **Left Grip** |
| **Speed-Eject Mag** | **B** *(left hand off gun)* |
| **Toggle Light & Laser** | **B** *(while left hand holds gun)* |
| **Grab Mag / Rack Handle / Load Shell** | **Left Trigger** *(at mag, belt, or handle)* |
| **Cycle Optic / Flip Magnifier** | Tap **Left Trigger** on optic |
| **Switch Fire Mode** | Tap **X** |
| **Attachment & NVG Interactions** | Hold **X + Left Trigger** *(at head or weapon attachment)* |

---

## Body & Gear Zones

![Body and Gear Zones](images/body-zones.png)

* **Primary & Secondary Holsters:** Reach to your **chest** (primary) or **right hip** (secondary) and squeeze **Right Grip** to draw.
* **Backpack (Grenades, C4 & Detonators):** Reach over your **left shoulder** and hold **Left Grip** to open your gear panel, then grab an item with **Right Grip**.
* **Tactical Tablet:** Reach to your **left lower back** and hold **Left Grip** for the full map, scoreboard, chat, and match status. Point & pull **Right Trigger** to interact, or tap **PIN** to float it hands-free.
* **Night Vision (NVG):** Bring your left hand to your head and press **X + Left Trigger**.
* **Glance Displays (No 2D HUD Needed):**
  * **Back of Left Hand:** Objective status & round timer.
  * **Back of Right Hand:** Magazine round count & spare mags.
  * **Left Palm Up** *(hand empty)*: Rotating holographic tactical map + live kill/objective feed.

---

## Weapon Handling

### Physical Reloading
Empty magazines and un-racked charging handles pulse with a subtle **amber highlight** so you always know the next step.

* **Rifles & Pistols:** Press **B** to drop the mag → grab a fresh mag from your **waist belt** with **Left Trigger** → push it into the magwell → pull the charging handle / slide if empty.
* **Pump Shotguns:** Hold with both hands and **pull/push the forend** along the barrel to pump. Grab shells from your **waist belt** with **Left Trigger** and push them into the loading port.

### Optics, Attachments & Throwables
* **Dual-Mode Optics & Magnifiers:** Tap **Left Trigger** on the optic. You can also hold **X + Left Trigger** on an optic to **slide it along the rail**, on a magnifier to **swing it up or down**, or on a variable scope to **twist its zoom ring**.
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
* **Upscaling** *(GRAPHICS)* — Built-in **NVIDIA DLSS** (RTX) and **AMD FSR 3.1 / 4** (all GPUs). Requires UEVR's *Native Stereo Fix* to be **off**.
* **Scope Performance** *(WEAPONS → SCOPES)* — If magnified scopes dip your framerate, turn off **Scope Shadows** or set **Scope Update Rate** to **Half**.

---

## Hosting a Multiplayer Server (VR Companion)

If you want to host a non-EAC server to play with others, install the server-side **[VR Companion](https://mod.io/g/insurgencysandstorm/m/vr-companion)** mutator from mod.io (ID `6567497`). It is **server-only**—clients don't need to download anything.

**What it solves for VR players on a server:**

* **Manual Reload Sync** — Lets you fire as soon as you finish a physical reload instead of waiting out the full server-side reload timer.
* **Immediate Weapon Swaps** — Removes server-side holster and draw delays so weapons grabbed from your body rig are ready to fire right away.
* **Smooth Roomscale Movement** — Accepts physical roomscale steps without server position corrections or rubber-banding.
* **Synced Chamber Racking** — Ejects and chambers rounds on the server when you rack the slide or charging handle in VR so ammo counts stay accurate.

See the [VR Companion mod.io page](https://mod.io/g/insurgencysandstorm/m/vr-companion) for details and to subscribe (`-Mods` and `-mutators=VRCompanion`).

---

## Credits

* Built on **UEVR** by praydog and contributors.
