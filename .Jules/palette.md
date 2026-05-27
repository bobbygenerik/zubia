## 2024-05-19 - Keyboard correction on search inputs
**Learning:** Found an opportunity in `history_screen.dart` where the search `TextField` lacks `autocorrect: false` and `enableSuggestions: false`. The user searches for specific language codes or exact phrases (like names or transliterated words) in the translation history, and the OS keyboard might inappropriately suggest corrections or auto-capitalize. Disabling these improves the search experience for non-standard or multi-lingual input.
**Action:** Always set `autocorrect: false` and `enableSuggestions: false` on search-related inputs.
