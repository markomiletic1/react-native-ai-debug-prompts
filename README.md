# 🔧 React Native AI Debugging Prompts

> Copy-paste prompt templates that actually work for debugging React Native apps with Claude, ChatGPT, Cursor, or any AI coding assistant.

**Stop getting generic StackOverflow answers from AI.** These structured prompts give the AI exactly the context it needs to give you an actionable fix on the first try.

---

## How It Works

Each prompt has:
- **The template** — with `[PLACEHOLDERS]` you fill in
- **Context guide** — what to paste alongside the prompt
- **Pro tip** — hard-won insight from shipping production RN apps

## Free Samples (8 of 30)

Below are 8 prompts from the full pack. The complete pack has 30 prompts across 6 categories.

---

### 🔧 [01] Metro Bundler Crash Decoder

**Prompt Template:**

```
I'm getting this Metro bundler error in my React Native project:

[PASTE ERROR]

My environment:
- React Native version: [VERSION]
- Expo SDK: [VERSION or "bare workflow"]
- Node version: [VERSION]
- OS: [macOS/Windows/Linux]

Diagnose the root cause. List the 3 most likely reasons ranked by probability.
For each, give me the exact terminal commands or file changes to fix it.
If it's a dependency conflict, show me how to identify which packages clash.
```

**What to include:** Paste the full terminal output including any stack trace. Include your `package.json` dependencies section if the error mentions module resolution.

**Pro tip:** Always include your full environment info. The same error message can have completely different causes across RN versions.

---

### 🧭 [06] Navigation Stack Crash Analyzer

**Prompt Template:**

```
My React Navigation setup is crashing/behaving unexpectedly:

Error or unexpected behavior:
[DESCRIBE THE ISSUE OR PASTE ERROR]

My navigation structure:
[DESCRIBE OR PASTE YOUR NAVIGATOR SETUP - e.g., Stack > Tabs > Stack]

React Navigation version: [VERSION]
Screen where it happens: [SCREEN NAME]
Navigation action that triggers it: [e.g., navigate, goBack, reset]

Diagnose why this navigation issue is happening. Show me the corrected
navigator setup. If the issue is with navigation params or screen lifecycle,
explain the correct pattern.
```

**What to include:** Describe your full navigator tree structure. Paste the relevant Navigator and Screen components. Include how you're calling navigation.

**Pro tip:** If you have deeply nested navigators, create a central `navigationRef` and use it for cross-navigator navigation instead of prop-drilling.

---

### 📊 [11] Infinite Re-render Loop Detector

**Prompt Template:**

```
My React Native component is stuck in an infinite re-render loop:

Error (if shown): [PASTE - e.g., "Too many re-renders"]
Component code:
[PASTE THE COMPONENT]

State management: [useState/useReducer/Context/Redux/Zustand]
Does it use useEffect: [yes/no, paste the dependency array]

Identify exactly which line or pattern is causing the infinite loop. Show me
the corrected component with the fix. Explain the underlying React rendering
rule I'm violating so I understand the pattern.
```

**What to include:** Paste the full component code. Include all hooks, effects, and callback definitions. If using Context, paste the Provider too.

**Pro tip:** The #1 cause of infinite re-render loops is object/function references in useEffect dependency arrays. Use the React DevTools Profiler to see exactly what's causing re-renders.

---

### ⚡ [16] FlatList / FlashList Performance Profiler

**Prompt Template:**

```
My list component is laggy/janky when scrolling:

List type: [FlatList/FlashList/SectionList]
Number of items: [NUMBER]
Item complexity: [DESCRIBE - images, nested components, animations]
Frame rate during scroll: [USE React Native Perf Monitor]
Device: [DEVICE MODEL]

My list implementation:
[PASTE THE LIST COMPONENT + RENDERITEM]

Optimize this list for 60fps scrolling. Audit my renderItem for performance
anti-patterns. Show me the optimized version with proper memoization,
getItemLayout, keyExtractor, and any other relevant optimizations.
Compare FlatList vs FlashList for my use case.
```

**What to include:** Paste your full list component including `renderItem`, `keyExtractor`, and any props. Include the item component code.

**Pro tip:** The #1 FlatList optimization: extract `renderItem` into a memoized component with `React.memo`. This alone can double your frame rate.

---

### 📱 [21] Android-Only Crash Debugger

**Prompt Template:**

```
My React Native app crashes on Android but works fine on iOS:

Crash description: [WHAT HAPPENS - force close, black screen, ANR dialog]
When it happens: [SPECIFIC TRIGGER OR RANDOM]
Android version(s) affected: [VERSIONS]
Device(s) affected: [ALL OR SPECIFIC MODELS]

Error from logcat (if available):
[PASTE: run `adb logcat *:E | grep -i "react\|fatal\|crash"` during crash]

React Native version: [VERSION]
Hermes enabled: [yes/no]

Diagnose this Android-specific crash. Show me how to get the full crash report,
identify if it's a JS, native, or Hermes issue, and provide the fix.
```

**What to include:** Run `adb logcat --clear && adb logcat *:E` right before reproducing the crash. Paste the relevant output.

**Pro tip:** Always test on the latest Android version. Google tightens permissions in every major release, and React Native libraries often lag behind in adapting.

---

### 🔗 [26] Supabase Auth Flow Debugger

**Prompt Template:**

```
My Supabase authentication isn't working correctly in React Native:

Problem: [LOGIN FAILS / TOKEN REFRESH FAILS / SESSION LOST / DEEP LINK AUTH REDIRECT FAILS]
Auth method: [Email/Password, OAuth, Magic Link, Phone]
Supabase JS version: [VERSION]
Storage for session: [AsyncStorage/SecureStore/MMKV]

Auth code:
[PASTE YOUR AUTH IMPLEMENTATION]

Error (if any):
[PASTE ERROR MESSAGE]

Fix this auth issue. Show me the correct implementation including: session
persistence setup, token refresh handling, auth state listener, and deep link
configuration for OAuth/Magic Link if relevant.
```

**What to include:** Paste your Supabase client initialization (including storage config) and your auth-related code.

**Pro tip:** Always use SecureStore (not AsyncStorage) for auth tokens. Always implement `onAuthStateChange` — it's the single most important auth setup step.

---

### 📱 [23] Keyboard Behavior Cross-Platform Fixer

**Prompt Template:**

```
The keyboard is causing layout issues in my React Native app:

Problem: [KEYBOARD COVERS INPUT / LAYOUT JUMPS / SCROLL DOESN'T WORK / DISMISS ISSUES]
Platform with issue: [iOS/Android/both - often different behavior]
Screen type: [FORM / CHAT / SEARCH / MODAL]

My current keyboard handling:
[PASTE THE RELEVANT CODE - KeyboardAvoidingView, ScrollView, etc.]

Fix the keyboard behavior to work correctly on both platforms. Handle: keyboard
appearance/dismissal animation, scroll-to-focused-input, keyboard dismiss on
tap outside, and any platform-specific quirks.
```

**What to include:** Paste the screen component including all Views, ScrollViews, and input fields. Show your KeyboardAvoidingView setup.

**Pro tip:** For complex forms, skip KeyboardAvoidingView entirely and use `react-native-keyboard-aware-scroll-view`. It handles everything automatically.

---

### 🔗 [28] Supabase Query N+1 Fixer

**Prompt Template:**

```
My Supabase queries are slow or I suspect I have an N+1 query problem:

Slow query or pattern:
[PASTE YOUR SUPABASE QUERY CODE]

Table structure: [DESCRIBE TABLES AND RELATIONSHIPS]
Data volume: [NUMBER OF ROWS IN RELEVANT TABLES]
Response time: [HOW SLOW]

Optimize this query pattern. If I have N+1 queries, show me how to use
Supabase's join syntax to fetch related data in a single request. If the query
itself is slow, suggest indexes and explain how to use Supabase's query
explain feature.
```

**What to include:** Paste all related Supabase queries. Describe table relationships (foreign keys).

**Pro tip:** If you ever find yourself looping and making queries inside the loop, you almost certainly need a nested select instead.

---

## Get the Full Pack

**The complete pack includes 30 prompts** across 6 categories, with full examples showing real input/output for every prompt.

**Categories:** Build & Configuration Errors, Navigation & Routing, State Management & Data Flow, Performance & Rendering, Platform-Specific Bugs, Supabase & Backend Integration

**You get:** Professionally formatted PDF + companion .md file for instant copy-paste.

👉 **[Get the full pack on Gumroad](https://mileticmarko.gumroad.com/l/reactnativeprompts)** — $9

---

## Who Made This

Built by a full-stack developer shipping React Native + Supabase apps in production. These prompts come from real debugging sessions, not theoretical examples.

## License

These sample prompts are free to use personally. The full pack is a paid product — please don't redistribute it. If you find these useful, consider purchasing the full pack or leaving a star ⭐ on this repo.

---

*Found a bug in a prompt? Open an issue. Want a prompt for a specific scenario? Open a feature request.*
