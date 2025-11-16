# Mahāsalilam Poster Project

This repository contains documentation and files for an **A0 poster** (841mm × 1189mm) about the **Mahāsalilam**, an ancient Vedāṅga Jyotiṣa text dated to c. 1800 BCE.

## Project Overview

**Subject:** The Mahāsalilam text and its scientific validation through astronomical dating.

**Format:** A0 poster designed as SVG code, editable in vector editors like Inkscape.

**Narrative Structure:** "Claim → Proof → Wow" across three columns:

1. **Column 1 (Left)**: "THE TEXT: THE ANCIENT CLAIM" - Introduces the Mahāsalilam and its scientific contents
2. **Column 2 (Middle)**: "THE PROOF: A PURĀṆIC CLUE" - Equinoctial full moon observations from Brahmāṇḍa Purāṇa with academic paper evidence
3. **Column 3 (Right)**: "THE 'WOW': A SOPHISTICATED SCIENCE" - Validates the ancient Maghādi astronomical system dating to 1800 BCE

---

## Poster Subject & Narrative

[cite_start]The subject of the poster is the **Mahāsalilam**, an ancient Vedāṅga Jyotiṣa text, and its scientific validation[cite: 1, 14, 295, 296, 306]. The poster's narrative will:

1.  [cite_start]**Introduce:** The *Mahāsalilam* text, highlighting its key scientific contents (e.g., planetary science, comet classification, cosmology)[cite: 1, 2, 3, 4, 5, 6, 7].
2.  **Prove:** Use the academic paper as the central evidence. [cite_start]This paper analyzes equinoctial full moon observations recorded in the *Brahmāṇḍa Purāṇa*[cite: 12, 110, 126, 127, 139].
3.  **Conclude:** Show that the paper's computer simulations date this ancient observation to **c. [cite_start]1800 BCE**[cite: 13, 193, 441, 447]. [cite_start]This scientifically validates the ancient date of the *Mahāsalilam's* "Maghādi" astronomical system, which the *Brahmāṇḍa Purāṇa* also followed[cite: 14, 296, 306, 447].

The layout should guide the reader through this "Claim -> Proof -> Wow" story.

---

### Asset References

External files referenced by the poster:

* **Content:** `./poster-content.md` (academic content about Mahāsalilam)
* **Academic Paper:** `../cahcblr.github.io/assets/ijhs/01_58_4.pdf`
* **Figure 1 (Equinoctial Plot):** `../cahc/cahc-utils/presentations/equinoctial-full-moon/bp-equinoctial-full-moon.png`
* **Figure 2 (Nakshatra Dial):** `../cahc/cahc-utils/jyotisha/images/ms-book/pg26-naks-circle.png`

---

### Detailed Requirements for SVG Structure

1.  **SVG Root:**
    * Set the `width` to `841mm` and `height` to `1189mm`.
    * Set a `viewBox` that matches these dimensions.

2.  **CSS Styles (in `<defs>`):**
    * `.guide-box`: A light gray fill (`#f0f0f0`) with a dashed stroke (`#cccccc`).
    * `.fig-placeholder`: A medium gray fill (`#d9d9d9`) with a solid stroke (`#aaaaaa`).
    * `.title-text`: Large font size (e.g., 28px), bold, text-anchor middle.
    * `.section-heading`: Medium font size (e.g., 20px), bold, text-anchor middle.
    * `.body-text`: A default font size (e.g., 12px) for any placeholder text.

3.  **Main Title Block:**
    * A `<rect>` (using `.guide-box`) at the top of the page (e.g., `y="20"`).
    * A `<text>` element (using `.title-text`) centered with the text: "MAHĀSALILAM: [Title Placeholder]"
    * A `<text>` element below it for authors: "Author(s) Placeholder"
    * A `<text>` element for the abstract/hook: "Hook/Abstract placeholder text..."

4.  **Column 1: "THE TEXT" (Left Column)**
    * A `<rect>` (using `.guide-box`) for the column.
    * A `<text>` element (using `.section-heading`) at the top of this column: "1. THE TEXT: THE ANCIENT CLAIM"
    * (No figure in this column).

5.  **Column 2: "THE PROOF" (Middle Column)**
    * A `<rect>` (using `.guide-box`) for the column.
    * A `<text>` element (using `.section-heading`) at the top: "2. THE PROOF: A PURĀṆIC CLUE"
    * A `<rect>` (using `.fig-placeholder`) for `fig1_equinox_plot.png`.
    * **Crucially:** Add a *commented-out* `<image>` tag directly after the placeholder rectangle, showing the correct `href` and dimensions:
        ``

6.  **Column 3: "THE 'WOW'" (Right Column)**
    * A `<rect>` (using `.guide-box`) for the column.
    * A `<text>` element (using `.section-heading`) at the top: "3. THE 'WOW': A SOPHISTICATED SCIENCE"
    * A `<rect>` (using `.fig-placeholder`) for `fig2_maghadi_dial.png`.
    * Add a *commented-out* `<image>` tag for this figure as well:
        ``

Please output the complete, ready-to-save `.svg` file in a single code block.
