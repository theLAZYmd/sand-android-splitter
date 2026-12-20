# Master Project Specification

- **Status:** `DRAFT`
- **Project:** `android-splitter`
- **Handover Target:** Executing AI Agent (e.g., Gemini 4 Carbon)

## 1. Overview & Problem Statement

A very simple Android restaurant bill splitter application targeting any restaurant in the UK. This is an **itemized bill splitter** (explicitly not a naive equal split of total cost divided by headcount). The core user flow is:
1. Take a photo of an itemized restaurant receipt.
2. Immediately recognize the items on the receipt and convert them into indexed, drag-and-droppable items (including item name, price, quantity, etc.).
3. Display a list of people attending the dinner (each with a dedicated person UI) on the right-hand side of the screen.
4. Drag and drop receipt items onto the people who ordered them (e.g., dragging a burger onto Person 1 and a drink onto Person 2) to automatically sum each person's itemized costs.
5. Calculate each person's final total from their assigned items plus their share of the service charge—split equally by headcount by default (UK convention), with a toggle/slider to switch service charge to proportional by ordered item value.

## 2. Scope

### In Scope
- **Receipt Photo Capture:** Take a picture of any UK restaurant bill/receipt containing itemized menu items.
- **Immediate On-Device Receipt Interpretation:** Automatically parse the photographed receipt **100% on-device** (bundled on-device OCR such as ML Kit Text Recognition Latin + a spatial UK receipt line parser; no cloud APIs, API keys, or network calls required) into an indexed list of drag-and-droppable items with name, price, quantity, and related line-item details.
- **People Sidebar & Person UI (Right-Hand Side):** Display the set of people attending the dinner in a right-hand sidebar, each represented by a color-coded **dot** drop target:
  - *Instant Zero-Typing Slots:* Pre-populate ready-to-drop colored dots (e.g., `You`, unnamed diner dots, …) with a single-tap `+` / quick headcount control so dragging works immediately without typing.
  - *Long-Press Radial Diner Menu (`A`–`Z` + `Edit` + `Recents` — Locked Choice):* Tap and hold on any diner dot so the dot slightly grows and reveals a **single continuous circular ring** (MUST NOT use a two-ring/concentric letter layout or a parallel vertical scroll bar) containing **28 options**—the 26 letter initials (`A`–`Z` clockwise, with **`A` straight up at 12 o'clock**) plus two action options:
    - **`Edit`:** Opens the manual text-entry fallback to type a full diner name (auto-saved to recents).
    - **`Recents`:** Dragging to the Recents area opens/selects from locally persisted recent diners right from the circular interaction so no separate slide-in drawer or always-on Recents bar is required on the main screen.
    - **Gesture & Feedback:** Drag outward and spin around the single ring to highlight the desired letter or action, then release to confirm. The menu **MUST** trigger light haptic tick feedback whenever the selection switches between sectors, show a thumb-safe magnified live callout, include a small center cancel dead-zone, and offset slightly inward from the right screen bezel/System Back edge.
  - *Local Recent Diners Persistence:* Store previously entered diner names locally to populate the radial menu's `Recents` picker without requiring network access.
- **Drag-and-Drop Item Assignment:** Allow the user to drag parsed receipt items and drop them onto a person in the sidebar to attribute who ordered what.
- **Itemized Per-Person Cost Attribution:** Automatically sum the cost of items assigned to each person (explicitly item-based splitting, not total divided equally by number of people).
- **UK Service Charge Distribution (Always-Visible Slider):**
  - *Default (Equal — UK Convention):* Split the service charge equally across the number of people involved.
  - *Alternate (Proportional):* Provide an **always-visible** UI slider/toggle to switch service charge splitting to be proportionate to the value of items each person ordered.
- **Pending Scope Details (`TBD`):** Handling shared dishes and multi-quantity items, automatic service-charge line extraction, manual item/service-charge editing, GBP penny-rounding rules, and unassigned item handling.

### Out of Scope (Non-Goals)
- `[TBD]`

## 3. Target Platform & Tech Stack

- **Platform / OS:** Android
- **Deliverable / Output Artifact:** `.apk` file
- **Target Locale / Domain:** UK restaurants (any restaurant receipt format)
- **Language(s) & Frameworks:** `[TBD]`
- **Build & Packaging Tooling:** `[TBD]`
- **Minimum Supported Versions / Dependencies:** `[TBD]`

## 4. Global Constraints & Non-Functional Requirements

- **Overriding UX Principle (Minimum Friction):** Minimize typing and button presses ("as few clicks/taps/types as possible"). Favor camera input, direct drag-and-drop manipulation, and always-visible primary controls (such as the service charge slider) over forms, dialogs, or multi-step menus.
- **Performance & Resource Limits:** `[TBD]`
- **Permissions, Security & Privacy:** `[TBD]`
- **Reliability & Offline / Failure Behavior:** Must operate **100% offline and on-device**—receipt capture, OCR/parsing, diner assignment, and bill calculation MUST NOT require network connectivity or external API keys. *(Additional failure/fallback behavior TBD.)*

## 5. Target Repository Layout

```text
[TBD]
```

## 6. Specification Index

| Area | Spec File | Status | Summary |
| :--- | :--- | :--- | :--- |
| Architecture | [architecture/specs.md](architecture/specs.md) | `DRAFT` | Architectural style, module boundaries, and verification gates |
| Components | [components/README.md](components/README.md) | `DRAFT` | Component spec registry (individual `<component>/specs.md` files TBD) |

## 7. Definition of Done (Executing Agent)

- Produces a valid, buildable Android `.apk` deliverable.
- `[Additional verification and acceptance criteria TBD]`
