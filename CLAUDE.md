# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Run CLI interactively
npm start
```

## Architecture

This is an ES module Node.js CLI that converts English text to Pig Latin.

**Entry point**: `src/index.js` - Monolithic file containing conversion logic and an interactive REPL using readline.

**Functions** (all defined in `src/index.js`):
- `toPigLatin(word)` - Converts a single word
- `convertToPigLatin(text)` - Converts text preserving punctuation/numbers

**Pig Latin rules implemented**:
- Vowel-start words: add "way" (apple → appleway)
- Consonant-start words: move leading consonants to end, add "ay" (hello → ellohay)
- No vowels: just add "ay" (rhythm → rhythmay)

**Not yet implemented**:
- No test framework or tests
- No separate module for core logic (no `src/pig-latin.js`)
- No Pig Latin detection (`isPigLatin`, `containsPigLatin`)
