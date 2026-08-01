# ui-design
🚀 Interactive Prototype CreationA high-fidelity, clickable prototype designed to simulate real-world mobile/web app interactions, bridging the gap between static wireframes and coded applications. This project demonstrates end-to-end UX workflow execution, motion design, and user-centered iteration.
# 🎓 CampusEats — Interactive UI/UX Mobile Prototype

CampusEats is a high-fidelity, mobile-first web prototype engineered to optimize and streamline on-campus food ordering. This repository contains the complete responsive single-file architecture, translating static wireframes into a tactile mobile application simulator directly inside the browser.

---

## 🎨 Design System & Visual Identity

The interface utilizes a highly accessible, campus-inspired palette managed entirely via modular CSS custom properties:
* **Primary Branding:** `---forest` (`#2F6E4E`) & `---forest-dark` (`#234F39`) — Establishes trust, freshness, and brand stability.
* **Action Accent:** `---orange` (`#FF8C42`) — Draws attention to interactive alerts, badges, and primary checkout buttons.
* **Surface Elements:** `---paper` (`#FBFAF7`) & `---line` (`#E9E4D8`) — Minimizes glare while maintaining structure.

---

## 🚀 Key UX Features Implemented

### 📱 1. Device Viewport Wrapper
* Styled inside a physical `375px × 812px` modern smartphone container with an integrated camera notch.
* Leverages smooth layout transitions (`0.32s cubic-bezier`) to shift views without desktop layout breakage.

### 🍱 2. Horizontal Scroll Discovery Matrix
* Includes a category row (`.fav-row`) supporting continuous touch/swipe scrolling.
* Minimizes layout shifts for optimized browsing speeds.

### 🛒 3. Dynamic Cart State Indicators
* Contains pre-styled notification badges (`.cart-badge`) built to scale into view with realistic bouncing animations (`cubic-bezier(.34,1.56,.64,1)`).
* Includes robust placeholder layouts for empty-cart states.

### 🕒 4. Scheduled Pick-up Engine
* Provides interactive time-slot components (`.slot.selected`) designed for selecting exact campus pick-up intervals.

---

## 🛠️ Technology Stack
* **Markup:** Semantic HTML5 Structure
* **Styling:** CSS3 (Variables, Flexbox Layouts, Keyframe Animations)
* **Target Environment:** Modern Mobile Browsers / Web Viewports

---
[index.html](https://github.com/user-attachments/files/30620713/index.html)
