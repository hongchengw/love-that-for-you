# Love That for You — Living Game Design Brief

**Status:** Concept and interaction are taking shape; sample script remains open for review.
**Purpose:** Record decisions and open questions before implementation.

## Concept

A fully front-end, retro-styled mini-game about one painfully awkward face-to-face encounter with a literal stranger on the street. The stranger comments judgmentally on the protagonist’s outfit, beginning fake-sweet, gradually noticing their own rudeness, and becoming more passive-aggressive. The humor is socially recognizable and safe to share professionally: no profanity, racism, or identity-targeted abuse.

**Working title:** *Love That for You*.

## Agreed direction

- **Interaction:** One escalating encounter, not a debate club or a social-media app.
- **Dialogue:** Four forced choice moments; each offers three prewritten replies. No free-text generation and no AI/backend dependency.
- **Branches:** Choices quietly accumulate toward different endings. Do not label the player as taking a “rude” or “nice” route; outcomes emerge from the pattern of choices.
- **Stranger:** Starts fake-sweet, gradually realizes their own rudeness, then responds by becoming more passive-aggressive.
- **Character identity:** Keep the player and stranger anonymous; identify speakers by dialogue-box position rather than displaying names.
- **Player outfit:** Give the protagonist a slightly weird but relatable outfit so the stranger’s judgment feels specific while players can still project themselves into the scene. The protagonist wears an oversized everyday hoodie and regular sneakers, with one boldly patterned scarf tied like a necktie. Keep the stick figure monochrome; the scarf pattern can be a restrained pastel accent. Playful, not identity-coded.
- **Judgment topic:** The stranger makes a petty, harmless comment about the scarf. Keep spoken remarks socially believable; save escalating absurdity mainly for background gags and endings.
- **Visuals and palette:** Expressive hand-drawn black-and-white stick figures with exaggerated, readable faces, against a chunky pixel-art dialogue box and retro UI. Keep the scene and UI mostly black-and-white with restrained pastel accents; choose exact pastel hues during implementation.
- **Animation:** A tiny storybook cutscene feel: subtle motion, expressive reactions, clear gestures, and well-timed beats.
- **Dialogue presentation:** Typewriter effect. Tapping/clicking during typing reveals the full line; a second tap/click continues. Once revealed, lines wait for the player, with no auto-advance timer.
- **Keyboard access:** Support keyboard navigation and selection for choices and dialogue; touch/click remains primary on phones.
- **Background:** Visual gags start ordinary and grow increasingly stupid and bizarre as the encounter escalates. Keep them harmless, mostly silent, and mostly non-interactive.
- **Audio:** Optional low-key original 8-bit style music generated in-browser, tiny sound effects, and a mute toggle. No third-party audio assets or license uncertainty.
- **Technical constraint:** Browser-only web app hosted on Vercel; no backend. Responsive across phone, tablet, and desktop browsers. Existing repository was empty apart from its initial README and `.gitignore`; implementation stack remains undecided.
- **Persistence:** Never save player progress or discovered endings; each session starts fresh.
- **Accessibility:** Readable text and sound controls; respect reduced-motion preferences and include an in-game override.

## Player-facing flow

1. Minimal title screen with a tiny how-to-play hint.
2. A surreal sidewalk vignette eases into a short encounter with a stranger.
3. The stranger opens with a superficially complimentary, judgmental remark.
4. At each of four beats, the player picks one of three authored replies. Choices accumulate quietly as the awkwardness escalates.
5. Stick-figure expressions and poses react; bizarre background gags evolve from ordinary to absurd without interrupting the conversation.
6. After choice four, accumulated choices determine one of several endings.
7. Offer replay; persist nothing between sessions.

**Target run length:** About three minutes.

## Creative guardrails

- Keep every spoken line profanity-free and suitable for professional sharing.
- Let the sting come from realistic, sugary passive-aggression and awkwardness, not slurs, racism, or punching down.
- Keep the stranger and situation fictional; do not imply real social-media connections or real-world posting.
- Make odd background humor visual and mostly non-interactive.
- Any music must be original browser-generated audio or have verified usage rights.

## Ending direction (approved to design)

The user delegated ending concepts to the designer: several endings, all wildly bizarre, paying off the choices and street encounter. Current draft pitches:

- **The Sidewalk Press Conference:** A pigeon starts a tiny press briefing; the stranger answers questions with a twig microphone.
- **The Compliment Tribunal:** A bus-stop queue silently forms a jury and submits tiny sticky-note verdicts on the stranger’s “compliment.”
- **The Confidence Seminar:** The stranger gives a lecture to a traffic cone, which receives a certificate.
- **The Extremely Polite Exit:** The player leaves calmly; the stranger’s wave spreads to crosswalk signals and pedestrians in a chain reaction.
- **The Outfit Ascension:** A flock of pigeons celebrates the outfit and crowns it with a ceremonial sash.

These are tonal pitches, not final scripted endings. Keep endings surreal, visually playable with stick figures and simple props, clean/professional, and triggered by accumulated choices rather than one obvious “correct” reply.

## Sample encounter script (draft for discussion)

**Cold open:** A quiet pastel street. The player walks by. A stranger steps into frame with a bright, practiced smile. No names; position and figure animation identify the speaker.

**Stranger, opening:** “That scarf is so… expressive. I wish I could pull off something with that much going on.”

### Choice 1 of 4

- “I like it, so it’s working for me.” *(quiet boundary)*
- “Thanks. I think. Was that the compliment?” *(deflect)*
- “Oh, I spent ages finding this scarf because…” *(over-explain)*

The stranger’s smile tightens a fraction, then resets.

**Stranger, beat 2:** “Oh, I meant it as a compliment. The confidence part, mostly.”

### Choice 2 of 4

- “Compliments usually don’t need a footnote.” *(boundary)*
- “Oh, no worries. I know what you meant.” *(smooth it over)*
- “It’s actually from this little shop, and I almost didn’t buy the scarf because…” *(over-explain)*

The stranger glances at the player, then at the sidewalk, realizing the comment sounded worse out loud.

**Stranger, beat 3:** “I’m hearing myself now. That did sound judgey. I was trying to be nice, though.”

### Choice 3 of 4

- “Then let’s leave it there.” *(boundary)*
- “You’re fine. It’s okay.” *(smooth it over)*
- “I’m going to keep walking. Have a good day.” *(exit)*

The stranger grows more defensive while trying to preserve the smile.

**Stranger, beat 4:** “Well, now I feel like I can’t compliment strangers anymore.”

### Choice 4 of 4

- “You can. Just don’t grade the scarf.” *(direct boundary)*
- “Okay. I should get going. Take care.” *(exit)*
- “Would you like to be chair of the outfit committee?” *(playful deflection)*

**Ending selection (hidden):** Choices add quiet points to response styles (boundary, over-explaining, smoothing things over, leaving, deflecting). The strongest accumulated style selects one ending; a tie is broken deterministically using the final choice. Do not display route names, scores, or moral judgments. Keep logic in small, testable front-end code.

**Draft ending payoffs:**

- Boundary-heavy: the Compliment Tribunal convenes at the bus stop, where a silent jury submits micro-verdicts.
- Over-explaining-heavy: the Sidewalk Press Conference begins; the pigeon reporter asks the stranger to clarify their original “compliment.”
- Smoothing-over-heavy: the stranger starts a confidence seminar for a traffic cone, which receives a tiny certificate.
- Exit-heavy: the player leaves politely; pedestrians and crosswalk signals wave in an increasingly elaborate chain reaction.
- Deflection-heavy: pigeons crown the outfit with a ceremonial sash and begin a serious street procession.

**Script tone note:** This is a working sample, not the locked final copy. Spoken lines should stay recognizable and awkwardly plausible; surreal absurdity lives in the silent world and eventual payoff.

## Decisions still to make

1. Review and finalize the sample stranger lines and all twelve replies.
2. Confirm how response styles map to the five endings.
3. Set dialogue typewriter speed and keyboard controls.
4. Finalize opening-title copy and whether it has a small start animation.
5. Set the exact list and pacing of normal-to-bizarre background gags.
6. Confirm music starts after the player taps Start; autoplay is blocked by many browsers.
7. Select implementation stack and local run/deploy expectations.
8. Agree on build checkpoints and when to push reviewed commits.
9. Confirm where the project will be shared and what credits it needs.
10. Decide mobile orientation/layout; recommend portrait-first on phones with a wider stage on desktop.

## Repository and delivery

- Local project: `/Users/yeonwoo/Projects/Personal/love_that_for_you`
- GitHub remote: `https://github.com/hongchengw/love-that-for-you`
- Current branch at discovery: `main`
- Do not publish or push unfinished work until implementation begins and the relevant changes are reviewed. Before pushing, verify the intended files and destination.
- Use parallel help only for independent work that benefits from it (for example, separate script ideation or an independent QA pass); keep one coherent implementation and verify the integrated result.
- The user requested an iterative requirements conversation before the build. Do not treat this draft as final approval to start implementation.

## Decision log

- **Title:** “Love That for You” selected as working title.
- **Scene:** User clarified face-to-face, outside on the street, with a literal stranger.
- **Tone:** Fake-sweet opening, escalating passive-aggression; no profanity.
- **Gameplay:** Four choices with three options each; accumulated choices quietly shape different endings.
- **Characters:** Black-and-white stick figures with exaggerated faces.
- **Background comedy:** Starts normal, grows bizarre; mostly visual, not a gameplay modifier.
- **Animation:** Subtle storybook cutscene, expressive reactions.
- **Presentation:** Typewriter dialogue; tap once to reveal, tap again to continue; no auto-advance.
- **Audio:** Optional original browser-generated chiptune and small sound effects.
- **Privacy:** No progress persistence.
