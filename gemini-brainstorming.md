# Brainstorming: RSI Pledge Store Automation (Playwright)

## 1. Project Objective
Develop a hybrid automation tool using Playwright to detect and rapidly purchase hull-limited ships on the Roberts Space Industries (RSI) pledge store during high-demand wave events (e.g., Invictus Launch Week, IAE). The goal is to complete the checkout flow in under 0.8 seconds to beat manual buyers.

## 2. Core Architecture
*   **Automation Framework:** Playwright (Node.js or Python).
*   **Execution Mode:** "Human-in-the-Loop" (Assisted Automation) via Headed Mode.
*   **Browser Strategy:** Connect to a pre-existing, everyday Google Chrome session using the Chrome DevTools Protocol (CDP) to inherit a genuine browser fingerprint, cache, and authenticated login state.

## 3. The Execution Flow
Because a fully automated, headless bot will be instantly blocked by Cloudflare's Bot Management, the script will handle the speed-critical components while relying on a human operator to satisfy behavioral checks.

1.  **State Injection:** User logs into the RSI account manually in a standard Chrome window before the wave begins.
2.  **DOM Polling:** The script connects to the browser and rapidly polls the target ship's pledge page, waiting for the "Add to Cart" button to become active.
3.  **The Trigger:** The moment stock is detected, the script clicks "Add to Cart" and navigates directly to the checkout URI.
4.  **The Hand-off (If Needed):** If Cloudflare injects a Turnstile challenge or reCAPTCHA at checkout, the script pauses execution (using a `waitForSelector` state). The human clicks the challenge box. 
5.  **Final Execution:** Once the challenge clears, the script instantly applies maximum Store Credit (to avoid credit card processing latency) and clicks "Place Order."

## 4. Threat Model & Mitigation
| Threat / Obstacle | Mitigation Strategy |
| :--- | :--- |
| **Cloudflare Fingerprinting** | Avoid headless mode entirely. Use `--remote-debugging-port` to drive a real Chrome installation. |
| **Checkout CAPTCHAs** | Do not attempt to script CAPTCHA solving. Rely on the human operator to manually clear the prompt while the script holds. |
| **Server Error 4226 (Rate Limit)** | Avoid aggressive F5 spamming before the wave time. Target the first wave of a release to avoid dealing with "ghost stock" stuck in other users' carts. |

## 5. Licensing, Liability, & Distribution
*   **Open Source License:** MIT License. 
*   **Legal Shield:** The MIT License's strict "AS IS" warranty disclaimer explicitly protects the author from being held liable for any damages, including lost pledges or revoked access.
*   **ToS Warning:** The `README.md` must feature a highly visible, plain-English disclaimer stating that the tool violates the RSI Terms of Service, carries a severe risk of a permanent account ban, and is strictly for educational purposes.