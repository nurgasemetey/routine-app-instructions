## 🛠️ Method 1: The Modern Path (HyperOS 1, 2, & 3)

Most Xiaomi devices from 2024–2026 use this path as the settings have been reorganized.

1. Open **Settings**.
    
2. Go to **Apps**.
    
3. Tap **Manage apps**.
    
4. Tap the **three vertical dots** in the top-right corner.
    
5. Select **Other settings** (this is a new sub-menu in recent updates).
    
6. Tap **Default apps**.
    
7. Select **Launcher** and pick your desired app (e.g., Nova, Niagara, or Lawnchair).
    

---

## 🏠 Method 2: The Classic Path (MIUI 14 and Older)

If you are on an older device or a specific regional ROM, try this shorter path:

1. Open **Settings**.
    
2. Tap on **Home screen**.
    
3. Tap on **Default launcher**.
    
4. Select your new launcher from the list.
    

---

## ⚠️ The "Gestures" Problem (Crucial)

Xiaomi has a known restriction: **Full-screen gestures only work with the System Launcher.** When you switch to a third-party launcher, the phone will automatically force you to use the **3-button navigation bar**. If you try to re-enable gestures in Settings, it will say "Not compatible."

## The Workaround (Non-Root)

To get gesture-like navigation back without using the 3-button bar:

1. Keep the **3-button navigation** enabled.
    
2. Download a third-party gesture app like **Fluid Navigation Gestures (FNG)** or **Edge Gestures**.
    
3. Follow the app's setup to hide the 3-button bar via an ADB command:
    
    > `adb shell settings put global force_fsg_nav_bar 1`
    
4. This allows you to use your own gestures over the custom launcher.
    

---

## 🔋 Essential Optimizations (Don't skip!)

Xiaomi's aggressive battery management may "kill" your launcher, causing it to revert to the system default or lag. Apply these settings to your new launcher app:

- **Autostart:** Go to **Settings > Apps > Manage apps > [Your Launcher]** and toggle **Autostart** to **ON**.
    
- **Battery Saver:** In the same menu, tap **Battery saver** and select **No restrictions**.
    
- **Lock in Recents:** Open your "Recents" (multitasking) screen, long-press your launcher's window, and tap the **Lock icon**. This prevents the system from clearing it from memory.
    

---

## ❓ Troubleshooting: "It keeps switching back!"

If your phone keeps reverting to the original launcher:

1. Go to **Settings > Apps > Manage apps**.
    
2. Search for **System Launcher** (or **POCO Launcher**).
    
3. Scroll to the bottom and tap **Clear defaults**.
    
4. The next time you hit the "Home" button, it will ask you which launcher to use—select your new one and check **"Always."**
