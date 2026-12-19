# Accessibility

Last updated 20 December 2026.

Severed Signal Studios Ab aims to make games that people can play regardless of
disability, language, or the devices they use. Accessibility is considered in
the design of each feature from the beginning. This statement describes our aims
and current practice, the accessibility features of our games and website, and
how to report a barrier.

## Scope

This statement applies to the public pages of `severedsignal.com` and its
subdomains, to the documents and videos that Severed Signal Studios Ab
publishes, and to all video games developed or published by Severed Signal
Studios Ab, now or in the future, including demos and test builds, on every
platform where they are offered. It does not cover services on our subdomains
that only the studio uses, games by other developers or publishers, or pages and
services run by others that our pages link to or use, such as digital
distribution platforms for games (stores), GitHub, Discord, social media, and
our newsletter provider.

This statement is voluntary. It describes our aims and current practice, and it
does not certify that any game or page conforms to a standard.

## In short

- We check our games against the Game Accessibility Guidelines and WCAG 2.2, and
  aim for WCAG 2.2 Level AA on the website. No formal conformance claim is made.
- Our games offer remappable controls, adjustable text size and contrast, sound
  captions, and settings that turn off flickering lights, head bob, and motion
  blur. Some features are still planned, and they are listed as such.
- The website follows your system's theme and contrast settings and your
  browser's zoom and text size, and every page can be used with a keyboard
  alone.
- Barriers can be reported on GitHub or by email. Email requires no account, and
  disclosing a disability is not required.
- We track each reported barrier in a public list of accessibility issues, but
  we cannot promise a response time.

## How we work

- We design accessibility into each feature as we build it, and review changes
  against our accessibility guidelines before release.
- We check our games against the [Game Accessibility
  Guidelines](https://gameaccessibilityguidelines.com/) and against [WCAG
  2.2](https://www.w3.org/TR/WCAG22/), using the W3C's [guidance on applying
  WCAG to software](https://www.w3.org/TR/wcag2ict-22/).
- We aim for WCAG 2.2 Level AA on the website.
- We track each known barrier until it is resolved, or until we explain why it
  cannot be resolved, and we record each barrier reported to us in our public
  list of accessibility issues.
- We aim to include disabled players in our playtests, and we welcome reports of
  barriers in any test build.
- When a game has spoken lines, we aim to subtitle every one and show who is
  speaking.
- We aim to caption every video we publish that contains speech or other
  meaningful sound, and to describe silent clips in text where the platform
  allows.
- Before release, we check our games and videos for flashing and patterns that
  may trigger seizures, using [IRIS](https://github.com/electronicarts/IRIS),
  Electronic Arts' open-source photosensitivity analysis tool. No check can
  guarantee that a game is safe for every person with photosensitive epilepsy,
  and we never describe a game as safe for it, as our [health
  warnings](https://severedsignal.com/health) explain.
- We aim for our games never to convey information by color alone, to have no
  strict time limits, and to offer their main accessibility settings before play
  begins.
- On our website, headings follow a logical order, each link says where it goes,
  and every image has a text description. We aim for the same in our other
  documents. Where a platform does not allow a text description, we describe the
  image in the accompanying text.

## Our games

This section describes the accessibility features of our games. Our games are
currently developed for Windows, macOS, and Linux, in English. Before a game is
released, this section describes its current development build, which may
change. Features that are not yet available are listed under [Planned
features](#planned-features). Where a game differs from this description, the
game is named.

### Before play

- The first time a game starts on a device, it offers Text Size, Sound Captions,
  Control Scheme, High Contrast, and Light Flicker before the main menu. The
  description of Light Flicker warns that flickering light can cause seizures. A
  screen reader reads the introduction to these settings first.
- Each setting shows a line that describes what it does.

### Controls

- Every action in play can be remapped, with two keyboard or mouse bindings and
  one controller binding for each, except that looking stays on the right stick
  of a controller. Menu navigation and the clicks of the Mouse control scheme
  cannot yet be remapped. On a keyboard, Escape always pauses.
- Keys are bound by their position on the keyboard, not by their letter, so the
  movement keys are in the same place on any layout. Prompts name each key as
  your own keyboard labels it. On a French keyboard, for example, the key that
  moves forward is labeled Z, and the prompt shows Z.
- Crouch, Sprint, and Scan can each be set to hold or toggle.
- Our games can be played with a keyboard and mouse, a keyboard alone, a mouse
  alone, a controller alone, or a touchscreen. Control Scheme, under Controls,
  selects keyboard and mouse, keyboard alone, or mouse alone, and Touch Controls
  adds on-screen controls.
- In the Mouse control scheme, no button needs to be held. Clicking walks and
  uses objects, and the view turns when the pointer rests at the edge of the
  screen, or by dragging if you prefer. Page Buttons, under Accessibility, lets
  you page through long lists with a button.
- On a controller, button prompts match Xbox, PlayStation, or Nintendo Switch
  controllers, Stick Response and Stick Deadzone adjust the sticks, and
  Vibration can be reduced to zero.
- Key Look Speed sets how fast the keys turn the view.
- No typing is required. Answers are chosen from lists.
- The menus use your system's pointer, so a size or color set there still
  applies.

### Seeing

- Text Size, under Accessibility, offers Normal, Large, and Largest. Long pages
  and lists scroll rather than run off the screen.
- Gamma and Contrast, under Display, adjust the whole screen, including the
  menus.
- High Contrast, under Display or with a key during play (H by default), grays
  out the scene. Doors and other objects you can use keep their colors, and gain
  an outline while Object Highlights is on.
- Colorblind Mode, under Accessibility, applies a correction filter for
  protanopia, deuteranopia, or tritanopia.
- Information is never conveyed by color alone. Focus is shown by a line or
  ring, objects you can use have an outline, and confirmed answers and new
  evidence are marked with a word or symbol as well as a color.
- Object Highlights outline the objects you can use, in a color you choose.
  While they are on, Scan outlines every such object at once. Prompts name the
  action and its key.
- The size and color of the aiming dot can be changed.
- The retro style draws the scene in large pixels with a fine dither pattern
  over it. Under Display, turn off Retro Filter to remove the pattern, and turn
  off Pixelated World to show the scene at your screen's resolution.

### Hearing

- Sound Captions describe each sound and show an arrow pointing to where it
  comes from, with a note when it is above or below you. Turn them on under
  Accessibility and choose where they appear. They follow Text Size.
- Music, voices, sound effects, and ambience have separate volume controls, and
  Audio Channels can be set to mono.
- We design our games so that no conclusion needed to progress depends on sound
  alone.

### Motion and comfort

- The camera does not shake, and there is no depth of field. Head Bob and Motion
  Blur, under Controls, remain off unless you turn them on.
- Field of View, Mouse Sensitivity, Key Look Speed, Stick Sensitivity, and
  Invert Y are under Controls.
- Light Flicker, under Accessibility, turns off flickering lamps and uneven
  glows, so that every light stays steady.
- When your system asks for reduced motion and the game can detect that setting,
  the menus show focus without its animation, and the credits open paused.
- In *Unaccounted*, the first time you open one particular door in the basement,
  the game moves you to the door and turns your view for a few seconds. This
  movement cannot currently be turned off.
- The [health warnings](https://severedsignal.com/health) list the settings that
  help with motion sickness, patterns, and long sessions.

### Time and saving

- Play has no time limits. The in-game clock advances only when you act, never
  on its own.
- You can pause at any time. You can save in ten slots or with a quick save, and
  three autosaves are kept alongside them without ever replacing your own saves.
- The game autosaves every five minutes of play by default. Under Gameplay, this
  can be changed to every two or ten minutes, or turned off.
- Everything you have found can be reread at any time.

### Screen readers

- Screen reader support depends on the platform. On Windows, macOS, and Linux,
  the menus provide screen readers with the name of each control and announce
  prompts and save messages.
- This support has not yet been tested with NVDA or Narrator. Slider values are
  not yet read aloud, and on Windows some descriptions do not yet reach screen
  readers.

### Planned features

The following features are planned but not yet available. Planned features may
change or be dropped before release. We list them so that you can tell us which
matter most to you.

- a plain, easy-to-read font for the menus
- menu boxes and art that grow with Text Size
- a setting that turns the view in fixed steps
- a setting that stops decorative motion in play, such as smoke, steam, and
  moving machinery
- a filter that ignores accidental repeated presses, and support for switch
  access
- remapping of menu navigation and of the Mouse control scheme's clicks
- menus read aloud through the system's text-to-speech, without a screen reader
- difficulty presets chosen when a new game starts
- teaching the controls during play, and a reminder of the current task
- in *Unaccounted*, a setting that turns off the movement at the basement door

## Website

The website has no settings of its own. It follows your system's light or dark
theme, its increased-contrast setting or contrast theme, and your browser's zoom
and text size. Every page can be used with a keyboard alone. The clips on the
homepage play silently on a loop, and each has its own controls to pause it.
When your system is set to reduce motion, each clip is shown still until you
start it. Apart from these clips and the devlog's clips, which play only when
you start them, the only animation is the thin reading-progress bar along the
top of the page, which follows your scrolling. The public pages run no
JavaScript and set no cookies. We aim for the website to work in any current
browser on a computer, tablet, or phone, with a screen reader or magnifier, and
at any zoom up to 400 percent.

The website has not been audited by an outside party. We check each change
ourselves against WCAG 2.2 Level AA in a current browser, in light and dark
themes, at a phone width, and with enlarged text. One limitation is known: when
your system is set to reduce motion, the homepage still downloads and plays the
moving copy of each clip out of sight.

## Report a barrier

If something makes one of our games or our website difficult or impossible to
use, please tell us, even if you are not sure it counts as a bug.

- Fill in the [accessibility
  form](https://github.com/Severed-Signal-Studios/.github/issues/new?template=2-accessibility.yml)
  on GitHub. For a game, name the game and its version. For a website barrier,
  name the page and your browser.
- Email [support@severedsignal.com](mailto:support@severedsignal.com). A GitHub
  account is not required.
- If you are unsure whether something is a barrier, ask on
  [Discord](https://discord.gg/nz9bkGb2Fv), and we will help you report it.

Please describe where the barrier occurs and what makes it difficult. If you
wish, you may also describe how much it affects you, how you play, any assistive
technology you use, which settings you have changed, and what would help.
Screenshots and recordings are not required. You may write in English or
Swedish.

Issues on GitHub are public, and other members of our Discord server can read
what is posted there, so please do not share medical details or anything else
you would rather keep private in either place. Email is not published. It is
stored by our email provider, Apple's iCloud Mail, and shared with others only
as our privacy policy describes. If you report by email, we record the barrier
in our public issues without your name or personal details, or add it to an
existing issue that covers it, and send you the issue's link so that you can
follow it.

Information about a disability, a health condition, or the assistive technology
you use is optional. If you share it with us privately, we use it only to
understand and resolve the barrier, on the basis of your explicit consent, which
we ask you to confirm in writing when we reply and which you may withdraw at any
time. Our [privacy policy](https://severedsignal.com/privacy#contact-title)
explains how we handle and keep this information.

## What happens next

We read every report and respond as soon as we can, but we cannot promise a
response time. We track each reported barrier in our public [list of
accessibility
issues](https://github.com/Severed-Signal-Studios/.github/issues?q=is%3Aissue+label%3Aaccessibility).

We work first on barriers that prevent someone from playing a game or using our
website, then on those that make it difficult, and then on minor inconveniences.
If a barrier cannot be fixed yet, we say so in the issue and share any
workaround we know. When a barrier comes from a game engine, an operating
system, a browser, or a store, we report it to the people behind that product
where they accept reports, and link that report from our issue when it is
public. When a fix is released, we say so in the issue and invite you to try it.

## Changes

This page is reviewed regularly and whenever necessary, and updated when we
change what it describes or learn that a platform it relies on has changed. The
date at the top shows the latest version. To suggest a change, use any of the
channels under [Report a barrier](#report-a-barrier).
