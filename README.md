# Mobile-Optimized French Anki Templates

This repository contains custom Anki card templates designed for learning French, specifically optimized for mobile devices (like iPhone 13).

## Features

- **Gamification**: XP system, streaks, achievements, and level-up notifications.
- **Mobile Friendly**: Touch-optimized buttons, responsive layout, and safe-area handling for notch devices.
- **Visuals**: Particle effects, confetti for achievements, and clean dark mode design.
- **Enhanced Dictionary**: Built-in dictionary for common words with grammar tips, frequency badges, and mnemonics.
- **Audio**: Text-to-speech integration with waveform animations.

## Files

- `anki_french_front_mobile.html`: The Front Template code.
- `anki_french_back_mobile.html`: The Back Template code.
- `anki_french_style_mobile.css`: The CSS Styling code.

## Installation

1. Open Anki on your desktop.
2. Go to **Tools** -> **Manage Note Types**.
3. Select your French note type (or add a new one) and click **Cards**.
4. **Front Template**: Paste the content of `anki_french_front_mobile.html`.
5. **Back Template**: Paste the content of `anki_french_back_mobile.html`.
6. **Styling**: Paste the content of `anki_french_style_mobile.css`.

## Required Fields

Ensure your Note Type has the following fields (case-sensitive):

- `Front`: The main French word (can include gender/type in parentheses, e.g., "chat (masc)").
- `Back`: The English meaning.
- `Context Sentence`: A French sentence using the word.
- `Context Meaning`: The English translation of the sentence.
- `Image`: (Optional) An image related to the word.

## Usage Notes

- **Gamification Data**: Progress (XP, streaks) is stored in the device's local storage. If you switch devices, this data will not carry over.
- **Dictionary**: The template includes a hardcoded dictionary for common words. You can extend the `frenchDict` object in the JavaScript section of the templates if needed.
