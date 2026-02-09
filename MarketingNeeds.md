# LightDial Marketing Asset Needs

To launch the landing page and Stream Deck Store page, we need the following assets. 

## 💰 Store & Pricing
*   **Price Point:** Finalize the launch price for the Stream Deck Store.
*   **Store Icon:** 288x288px (and other required sizes) high-res icon.
*   **Store Hero:** 1440x720px background image for the store listing.

## 📸 Critical Assets

### 1. High-Quality Photography (Lifestyle)
*   **The "Money" Shot:** A photo of the Stream Deck + on a desk, with the LightDial LCDs active, ideally matching the physical lighting in the background (e.g., warm amber room lighting matching the LCD color).
*   **Action Shot:** A hand reaching for a dial, showing the tactical nature of the control.
*   **Multi-Device Shot:** Stream Deck + alongside other smart home gear.

### 2. LCD Screenshots (Digital)
*Note: Since the Stream Deck renders these locally, we can automate the "simulated" look, but real photos of the screen are better for "vibe".*

*   **Multi-Mode Bar:** Showing Brightness, Color Temp, and Hue indicators.
*   **Gauge Layout:** Showing a specific percentage (e.g., 75%).
*   **Fill Layout:** Showing a vivid color (e.g., Deep Purple or Ocean Blue).
*   **Offline State:** Showing the "Offline" layout to demonstrate resilience.

### 3. Application Screenshots
*   **Property Inspector:** Showing the device picker and the unified global settings (SmartThings OAuth, etc.).
*   **Stream Deck UI:** How the actions look in the sidebar.

---

## 🛠 Automation & Capture Strategy

### 🖥 LCD Screen Captures (Digital)
We can "automate" the generation of LCD previews by running the layout renderer in a headless browser (since they are standard JSON/HTML/CSS-like structures). 
*   **Option A (The "Clean" Way):** Use a script (Puppeteer/Playwright) to load our layout JSONs into a mock Stream Deck environment and save 200x100 PNGs.
*   **Option B (The "Real" Way):** Use the **Stream Deck Simulator** or **Debug Mode**. When running in debug mode, you can often inspect the LCD windows in Chrome at `http://localhost:23654`. You can take high-res digital screenshots there.

### 📱 Phone Photography Tips
If taking photos with your phone (like the referenced image):
1.  **Lower Exposure:** The LCD is much brighter than your desk. Tap and slide down to avoid "blooming" or white-washing the text.
2.  **Clean the Lens:** Fingerprints on the lens cause light streaks from the LEDs.
3.  **Macro Mode:** Get close enough to see the pixel detail of the LCD, which looks very "pro" in marketing.

---

## 📝 Copy & Meta
*   **Social Preview Image:** 1200x630px image for Twitter/GitHub previews.
*   **Favicon:** App icon in multiple sizes.
*   **Store Description:** Finalized version of the marketing copy (done).
