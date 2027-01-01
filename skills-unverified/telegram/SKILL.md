# Lusor Hiring Challenge: Telegram Skill Submission

## Summary
This PR adds an unverified skill for **Telegram** (`org.telegram.messenger` / `ph.telegra.Telegraph`) under `skills-unverified/telegram/`.

## App Evaluation
- **Target app:** Telegram (Tier 2: Core app stress evaluations)
- **Device tested:** Samsung Galaxy A36 (SM-A366E), Android 14
- **Connection:** Wireless Debugging (adb TLS 1.3 + SPAKE2) via `phone-cli`
- **Tasks completed:** 5/5 realistic multi-step tasks (all passing)

### Tasks Verified
1. **Public Channel Search** — Search "BBC News", open verified channel, scroll posts
2. **Theme Change** — Settings → Chat Settings → Color theme → Select Pink 🌷
3. **Text Scaling** — Settings → Chat Settings → Message text size slider (swipe interaction)
4. **Bot Interaction** — Global search "@QuizBot" → Open bot → View description
5. **Global Search "Stickers"** — Search → Tap verified @Stickers bot

## Skill Document
**Location:** `skills-unverified/telegram/SKILL.md`

Covers:
- Opening (Android/iOS package IDs)
- Welcome screen handling (never auto-complete sign-in)
- Chat reading (tabs by label: Chats/Contacts/Settings)
- Global search flow (Chats/Channels/Apps/Posts/Media/Downloads sections)
- Theme settings (6 themes with emoji labels)
- Text size slider (swipe interaction, accessibility quirk noted)
- Constraints (read-only, no send/delete/modify)
- Interruptions (permissions, import prompts, backup)

## Redacted Proof
**Location:** `PROOF.md`

Contains before/after comparison showing identical results with and without the skill. No sensitive data included.

## phone-cli Bug Reports (for maintainers)

### 1. Samsung USB Direct ADB Driver Conflict (Windows)
**Severity:** Medium  
**Description:** `phone-cli` built-in Direct ADB fails to claim USB interface on Samsung devices because Windows loads an incompatible driver for the ADB interface (VID_04E8 PID_6860 MI_03).  
**Workaround:** Use Wireless Debugging + system `adb` (install Android Platform Tools).  
**Suggested fix:** Detect Samsung VID/PID and auto-fallback to system adb, or document Windows driver fix.

### 2. Wireless Debugging Port Expiry
**Severity:** Low  
**Description:** Android Wireless Debugging port closes when "Pair device with pairing code" screen is exited. `phone-cli android pair` fails with connection refused.  
**Workaround:** Keep pairing screen open during pair, or re-pair each session.  
**Suggested fix:** Add warning in `doctor` output when wireless device disappears.

### 3. Lease Required for Paired Device Visibility
**Severity:** Low  
**Description:** `phone-cli devices` doesn't list wireless-paired device until `lease acquire` is called.  
**Workaround:** Run `phone lease acquire -d <guid>` before commands.  
**Suggested fix:** Auto-acquire lease on successful pair, or show paired devices in `devices` output.

### 4. Slider Accessibility Value Stale
**Severity:** Low  
**Description:** Telegram's "Message text size" slider shows value "16" in UI tree before and after swipe — visual change occurs but accessibility node not updated.  
**Impact:** Skills can't verify slider position via tree; must rely on visual confirmation.  
**Suggested fix:** Document in skill; no CLI fix needed.

### 5. Slider Elements Reject Tap/Long-tap
**Severity:** Low  
**Description:** `tap e13` (slider ref) returns "requires screen checker; nothing was tapped". Must use coordinate tap or swipe.  
**Workaround:** Use `swipe left/right` or coordinate `tap x y`.  
**Suggested fix:** Improve error message to suggest swipe for slider elements.

---

## Checklist
- [x] Starred lusor-ai/lusor on GitHub
- [x] Followed Lusor on LinkedIn
- [x] Completed 3-5 realistic multi-step tasks
- [x] Documented bugs and app quirks
- [x] Created battle-tested skill at `skills-unverified/telegram/SKILL.md`
- [x] Provided redacted before/after proof with device details
- [x] No credentials, personal details, or sensitive data in any file
