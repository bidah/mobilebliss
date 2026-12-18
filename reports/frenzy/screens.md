# frenzy - friends only: screens

103 screens in capture order. The written report is on [mobilebliss.io](https://www.mobilebliss.io/report/frenzy), or see them by [flow](flows.md).

<a id="s0001"></a>

## 1. Notification priming

Custom pre-prompt is the very first screen, before any welcome; the allow button has an animated glow

- id: `s0001`
- Flow: [Onboarding](flows.md#onboarding)
- Patterns: Permission Priming
- Elements: Dialog, Button, Icon

<img src="screens/s0001.webp" alt="Notification priming" width="280">

<a id="s0002"></a>

## 2. Notification permission

- id: `s0002`
- Flow: [Onboarding](flows.md#onboarding)
- Patterns: Permission Priming
- Elements: System Alert

<img src="screens/s0002.webp" alt="Notification permission" width="280">

<a id="s0003"></a>

## 3. Are you ready

Black screen with a flash warning before an intro animation

- id: `s0003`
- Flow: [Onboarding](flows.md#onboarding)
- Patterns: Welcome
- Elements: Button

<img src="screens/s0003.webp" alt="Are you ready" width="280">

<a id="s0004"></a>

## 4. Manifesto intro

Auto-playing manifesto video: 'social media is dead'. Play and sound toggles sit top left

- id: `s0004`
- Flow: [Onboarding](flows.md#onboarding)
- Patterns: Walkthrough
- Elements: Animation

<img src="screens/s0004.webp" alt="Manifesto intro" width="280">

<a id="s0005"></a>

## 5. Enter phone number

Sign-up is phone number only. 'frenzy is early access' sits above the field; the manifesto ends on MORE SOCIAL LESS MEDIA

- id: `s0005`
- Flow: [Onboarding](flows.md#onboarding)
- Patterns: Sign Up
- Elements: Text Field, Picker, Animation

<img src="screens/s0005.webp" alt="Enter phone number" width="280">

<a id="s0006"></a>

## 6. Country picker

- id: `s0006`
- Flow: [Onboarding](flows.md#onboarding)
- Patterns: Sign Up
- Elements: Bottom Sheet, Search Bar, List

<img src="screens/s0006.webp" alt="Country picker" width="280">

<a id="s0007"></a>

## 7. Enter your phone number

'you've got early access' under the title; no keyboard shown on the cloud device

- id: `s0007`
- Flow: [Onboarding](flows.md#onboarding)
- Patterns: Sign Up
- Elements: Text Field, Picker, Button, Legal Text, Icon Button

<img src="screens/s0007.webp" alt="Enter your phone number" width="280">

<a id="s0008"></a>

## 8. Country search

- id: `s0008`
- Flow: [Onboarding](flows.md#onboarding)
- Patterns: Sign Up, Search Results
- Elements: Bottom Sheet, Search Bar, List, Keyboard

<img src="screens/s0008.webp" alt="Country search" width="280">

<a id="s0009"></a>

## 9. Phone number filled

A valid US number turns 'get me in' pink; the field formats it as you type

- id: `s0009`
- Flow: [Onboarding / Signing up](flows.md#onboarding--signing-up)
- Patterns: Sign Up
- Elements: Text Field, Picker, Keyboard, Button, Legal Text

<img src="screens/s0009.webp" alt="Phone number filled" width="280">

<a id="s0010"></a>

## 10. Verify your number

Six-digit SMS code; resend unlocks after 60 seconds

- id: `s0010`
- Flow: [Onboarding / Signing up](flows.md#onboarding--signing-up)
- Patterns: Verification, Sign Up
- Elements: Code Input, Link

<img src="screens/s0010.webp" alt="Verify your number" width="280">

<a id="s0011"></a>

## 11. Got an invite or code

Right after phone verification: 'frenzy is invite-only', but there is a way in without a code

- id: `s0011`
- Flow: [Onboarding / Signing up](flows.md#onboarding--signing-up)
- Patterns: Onboarding Question, Invite & Referral
- Elements: Button, Illustration

<img src="screens/s0011.webp" alt="Got an invite or code" width="280">

<a id="s0012"></a>

## 12. You got early access

After 'checking capacity', a holographic invite-only ticket flashes YOU'RE IN and lands in a sheet, even without an invite code

- id: `s0012`
- Flow: [Onboarding / Signing up](flows.md#onboarding--signing-up)
- Patterns: Success
- Elements: Animation, Bottom Sheet, Button

<img src="screens/s0012.webp" alt="You got early access" width="280">

<a id="s0013"></a>

## 13. When is your birthday

Age gate right after access: 'we need to check you're old enough to be here'; the wheel starts exactly 18 years back

- id: `s0013`
- Flow: [Onboarding / Signing up](flows.md#onboarding--signing-up)
- Patterns: Onboarding Question
- Elements: Date & Time Picker, Icon Button

<img src="screens/s0013.webp" alt="When is your birthday" width="280">

<a id="s0015"></a>

## 15. Birthday set

A valid date unlocks the pink arrow and adds a star-sign line ('sagittarius · never on schedule, but always on time')

- id: `s0015`
- Flow: [Onboarding / Signing up](flows.md#onboarding--signing-up)
- Patterns: Onboarding Question
- Elements: Date & Time Picker, Icon Button

<img src="screens/s0015.webp" alt="Birthday set" width="280">

<a id="s0016"></a>

## 16. What's your name

- id: `s0016`
- Flow: [Onboarding / Signing up](flows.md#onboarding--signing-up)
- Patterns: Onboarding Question
- Elements: Text Field, Keyboard, Icon Button

<img src="screens/s0016.webp" alt="What's your name" width="280">

<a id="s0017"></a>

## 17. Choose a profile font

Your name rendered in 10+ display fonts (Classic, Rounded, Bold, Gothic Lo-fi, Dots, Fancy, Comic, Broken...); can be changed later

- id: `s0017`
- Flow: [Onboarding / Personalising the profile](flows.md#onboarding--personalising-the-profile)
- Patterns: Onboarding Question, Edit Profile
- Elements: Bottom Sheet, Grid, Selectable Option, Icon Button

<img src="screens/s0017.webp" alt="Choose a profile font" width="280">

<a id="s0018"></a>

## 18. Choose a profile font (scrolled)

18 fonts in all (Geometric, Stencil, Pixel, Heavy, Mono, Scribble, Gothic, Editorial, Puff, Western...). Each font gives the name a one-line vibe: Bold = 'impossible to ignore'

- id: `s0018`
- Flow: [Onboarding / Personalising the profile](flows.md#onboarding--personalising-the-profile)
- Patterns: Onboarding Question, Edit Profile
- Elements: Bottom Sheet, Grid, Selectable Option, Icon Button

<img src="screens/s0018.webp" alt="Choose a profile font (scrolled)" width="280">

<a id="s0019"></a>

## 19. Claim your username

- id: `s0019`
- Flow: [Onboarding / Personalising the profile](flows.md#onboarding--personalising-the-profile)
- Patterns: Onboarding Question
- Elements: Text Field, Keyboard, Icon Button

<img src="screens/s0019.webp" alt="Claim your username" width="280">

<a id="s0020"></a>

## 20. Username taken

Live availability check while typing: 'that one's taken'

- id: `s0020`
- Flow: [Onboarding / Personalising the profile](flows.md#onboarding--personalising-the-profile)
- Patterns: Onboarding Question, Error
- Elements: Text Field, Keyboard, Inline Validation, Icon Button

<img src="screens/s0020.webp" alt="Username taken" width="280">

<a id="s0021"></a>

## 21. Username available

Available: a check mark and 'ok that's a good one'; the arrow turns pink

- id: `s0021`
- Flow: [Onboarding / Personalising the profile](flows.md#onboarding--personalising-the-profile)
- Patterns: Onboarding Question, Success
- Elements: Text Field, Keyboard, Inline Validation, Icon Button

<img src="screens/s0021.webp" alt="Username available" width="280">

<a id="s0022"></a>

## 22. Add a photo of you

Profile photo step with an animated cut-out example; no skip button

- id: `s0022`
- Flow: [Onboarding / Personalising the profile](flows.md#onboarding--personalising-the-profile)
- Patterns: Onboarding Question, Edit Profile
- Elements: Avatar, Animation, Button

<img src="screens/s0022.webp" alt="Add a photo of you" width="280">

<a id="s0023"></a>

## 23. Photo source options

- id: `s0023`
- Flow: [Onboarding / Personalising the profile](flows.md#onboarding--personalising-the-profile)
- Patterns: Onboarding Question
- Elements: Action Sheet, Button

<img src="screens/s0023.webp" alt="Photo source options" width="280">

<a id="s0024"></a>

## 24. Profile photo preview (no face warning)

After cropping, a photo with no detected face gets 'replace photo' or 'continue anyway'. Real face photos were dropped silently ('photo too small')

- id: `s0024`
- Flow: [Onboarding / Personalising the profile](flows.md#onboarding--personalising-the-profile)
- Patterns: Edit Profile
- Elements: Avatar, Button

<img src="screens/s0024.webp" alt="Profile photo preview (no face warning)" width="280">

<a id="s0025"></a>

## 25. How frenzy works: create spaces

Interactive tutorial: drag friend bubbles into the dashed square to build a space

- id: `s0025`
- Flow: [Onboarding / Learning how frenzy works](flows.md#onboarding--learning-how-frenzy-works)
- Patterns: Walkthrough
- Elements: Avatar, Animation

<img src="screens/s0025.webp" alt="How frenzy works: create spaces" width="280">

<a id="s0026"></a>

## 26. Space created: full frenzy gang

All three friends dragged in: the space gets a name and a gradient

- id: `s0026`
- Flow: [Onboarding / Learning how frenzy works](flows.md#onboarding--learning-how-frenzy-works)
- Patterns: Walkthrough, Success
- Elements: Animation, Avatar

<img src="screens/s0026.webp" alt="Space created: full frenzy gang" width="280">

<a id="s0028"></a>

## 28. How frenzy works: try packs together

Packs are shareable activities in a swipeable carousel: Raise a Little Pet (Collab, 1.3M plays), Runway Rivals (Games, 527K)

- id: `s0028`
- Flow: [Onboarding / Learning how frenzy works](flows.md#onboarding--learning-how-frenzy-works)
- Patterns: Walkthrough
- Elements: Carousel, Card, Button

<img src="screens/s0028.webp" alt="How frenzy works: try packs together" width="280">

<a id="s0029"></a>

## 29. How frenzy works: unleash group chaos

Each tap drops a chat moment: a Cup pong game card, an AI image ('would you love me if i were a worm' from luke), stickers falling with physics

- id: `s0029`
- Flow: [Onboarding / Learning how frenzy works](flows.md#onboarding--learning-how-frenzy-works)
- Patterns: Walkthrough
- Elements: Animation, Card, Button

<img src="screens/s0029.webp" alt="How frenzy works: unleash group chaos" width="280">

<a id="s0030"></a>

## 30. How frenzy works: share with your people

Last tutorial step: post a photo made with a pack ('Outfit of the day') to your friends

- id: `s0030`
- Flow: [Onboarding / Learning how frenzy works](flows.md#onboarding--learning-how-frenzy-works)
- Patterns: Walkthrough
- Elements: Card, Button

<img src="screens/s0030.webp" alt="How frenzy works: share with your people" width="280">

<a id="s0031"></a>

## 31. Find your friends (contacts priming)

Your avatar in the middle with friend bubbles orbiting; only option is 'allow contacts'

- id: `s0031`
- Flow: [Onboarding / Finding friends](flows.md#onboarding--finding-friends)
- Patterns: Permission Priming
- Elements: Avatar, Animation, Button

<img src="screens/s0031.webp" alt="Find your friends (contacts priming)" width="280">

<a id="s0032"></a>

## 32. Fake system dialog: allow contacts

Custom dialog styled like the iOS permission alert, with a glowing 'find friends' button, shown before the real system prompt

- id: `s0032`
- Flow: [Onboarding / Finding friends](flows.md#onboarding--finding-friends)
- Patterns: Permission Priming
- Elements: Dialog, Button

<img src="screens/s0032.webp" alt="Fake system dialog: allow contacts" width="280">

<a id="s0033"></a>

## 33. System contacts permission

Real iOS prompt lines up exactly with the fake one before it (same layout, 'Continue' where 'find friends' was)

- id: `s0033`
- Flow: [Onboarding / Finding friends](flows.md#onboarding--finding-friends)
- Patterns: Permission Priming
- Elements: System Alert

<img src="screens/s0033.webp" alt="System contacts permission" width="280">

<a id="s0034"></a>

## 34. iOS contacts access choice

iOS 18+ limited-access sheet: Select Contacts or Share All (this phone has 0)

- id: `s0034`
- Flow: [Onboarding / Finding friends](flows.md#onboarding--finding-friends)
- Patterns: Permission Priming
- Elements: System Alert, Button

<img src="screens/s0034.webp" alt="iOS contacts access choice" width="280">

<a id="s0035"></a>

## 35. No friends here yet

With no contacts on frenzy: 'you're early... we'll let you know when they show up'

- id: `s0035`
- Flow: [Onboarding / Finding friends](flows.md#onboarding--finding-friends)
- Patterns: Empty State
- Elements: Avatar, Button

<img src="screens/s0035.webp" alt="No friends here yet" width="280">

<a id="s0036"></a>

## 36. Who gets your invites?

The invite gate: a stack of holographic 'ADMIT ONE / YOU'RE IN' tickets with your avatar as 'invited you'; frenzy is invite-only

- id: `s0036`
- Flow: [Onboarding / Invite wall](flows.md#onboarding--invite-wall)
- Patterns: Invite & Referral
- Elements: Card, Animation, Avatar, Button

<img src="screens/s0036.webp" alt="Who gets your invites?" width="280">

<a id="s0037"></a>

## 37. Invite 5 friends to get early access

Hard gate: 5 ticket slots fill as you add contacts; counter top right (0); no skip button

- id: `s0037`
- Flow: [Onboarding / Invite wall](flows.md#onboarding--invite-wall)
- Patterns: Invite & Referral, Empty State
- Elements: Search Bar, Progress Bar, Icon Button, List

<img src="screens/s0037.webp" alt="Invite 5 friends to get early access" width="280">

<a id="s0038"></a>

## 38. Invite wall menu

Menu: help, why 5 friends?, edit profile. No skip or log out

- id: `s0038`
- Flow: [Onboarding / Invite wall](flows.md#onboarding--invite-wall)
- Patterns: Invite & Referral
- Elements: Action Sheet

<img src="screens/s0038.webp" alt="Invite wall menu" width="280">

<a id="s0039"></a>

## 39. Why do I need to invite 5 friends?

'frenzy is friends only. no influencers, no brands, no ads... connection doesn't work without friends!'

- id: `s0039`
- Flow: [Onboarding / Invite wall](flows.md#onboarding--invite-wall)
- Patterns: Invite & Referral
- Elements: Bottom Sheet, Button

<img src="screens/s0039.webp" alt="Why do I need to invite 5 friends?" width="280">

<a id="s0040"></a>

## 40. Invite a number directly

Typing a phone number into contact search offers 'Invite <number> via' Share Link or Messages

- id: `s0040`
- Flow: [Onboarding / Invite wall](flows.md#onboarding--invite-wall)
- Patterns: Invite & Referral, Search
- Elements: Search Bar, Icon Button, Keyboard

<img src="screens/s0040.webp" alt="Invite a number directly" width="280">

<a id="s0041"></a>

## 41. Invite share sheet

Shared invite preview: 'Rodrigo got you in' with the frenzy cat icon, frenzyapp.com

- id: `s0041`
- Flow: [Onboarding / Invite wall](flows.md#onboarding--invite-wall)
- Patterns: Invite & Referral, Share
- Elements: System Share Sheet

<img src="screens/s0041.webp" alt="Invite share sheet" width="280">

<a id="s0042"></a>

## 42. First invite counted (1/5)

Just copying the share link fills a slot: the counter goes 0 -> 1/5 with no proof the invite was sent or accepted

- id: `s0042`
- Flow: [Onboarding / Invite wall](flows.md#onboarding--invite-wall)
- Patterns: Invite & Referral, Success
- Elements: Progress Ring, Avatar, Search Bar

<img src="screens/s0042.webp" alt="First invite counted (1/5)" width="280">

<a id="s0043"></a>

## 43. Second invite counted (2/5)

Each copied link fills a slot with a random cat avatar and the number

- id: `s0043`
- Flow: [Onboarding / Invite wall](flows.md#onboarding--invite-wall)
- Patterns: Invite & Referral
- Elements: Progress Ring, Avatar

<img src="screens/s0043.webp" alt="Second invite counted (2/5)" width="280">

<a id="s0044"></a>

## 44. Third invite counted (3/5)

- id: `s0044`
- Flow: [Onboarding / Invite wall](flows.md#onboarding--invite-wall)
- Patterns: Invite & Referral
- Elements: Progress Ring, Avatar

<img src="screens/s0044.webp" alt="Third invite counted (3/5)" width="280">

<a id="s0045"></a>

## 45. Fourth invite counted (4/5)

Invites persist after relaunching the app; relaunching does not skip the gate

- id: `s0045`
- Flow: [Onboarding / Invite wall](flows.md#onboarding--invite-wall)
- Patterns: Invite & Referral
- Elements: Progress Ring, Avatar

<img src="screens/s0045.webp" alt="Fourth invite counted (4/5)" width="280">

<a id="s0046"></a>

## 46. Gate unlocked (5/5)

At 5 invites the counter turns into a pink 'next' button; a 6th slot appears to keep inviting

- id: `s0046`
- Flow: [Onboarding / Invite wall](flows.md#onboarding--invite-wall)
- Patterns: Invite & Referral, Success
- Elements: Button, Avatar

<img src="screens/s0046.webp" alt="Gate unlocked (5/5)" width="280">

<a id="s0047"></a>

## 47. Friends (home)

Home is a friends list: your own 'brain dump' space on top, a shimmering 'Invite friends / refer for more features' card, tab bar with a giant pink cat button

- id: `s0047`
- Flow: [Home / Friends list](flows.md#home--friends-list)
- Patterns: Home, Empty State
- Elements: List, Avatar, Card, Tab Bar, Floating Action Button, Icon Button

<img src="screens/s0047.webp" alt="Friends (home)" width="280">

<a id="s0048"></a>

## 48. Camera with effects

Cat button opens a camera; effect packs in a strip below (recents, effects, appearance, scene). Camera access is primed inline

- id: `s0048`
- Flow: [Create / Camera with effects](flows.md#create--camera-with-effects)
- Patterns: Create & Edit, Permission Priming
- Elements: Carousel, Tabs, Button, Icon Button

<img src="screens/s0048.webp" alt="Camera with effects" width="280">

<a id="s0049"></a>

## 49. Appearance effects

Face filters such as dog ears and cat ears; categories also include scene and distortion

- id: `s0049`
- Flow: [Create / Camera with effects](flows.md#create--camera-with-effects)
- Patterns: Create & Edit
- Elements: Carousel, Tabs

<img src="screens/s0049.webp" alt="Appearance effects" width="280">

<a id="s0050"></a>

## 50. Photo library full access prompt

Asks for full library access the first time you pick a photo in the editor

- id: `s0050`
- Flow: [Create / Camera with effects](flows.md#create--camera-with-effects)
- Patterns: Permission Priming
- Elements: System Alert

<img src="screens/s0050.webp" alt="Photo library full access prompt" width="280">

<a id="s0051"></a>

## 51. Photo editor

Right toolbar: resize, timer, text, sticker, draw, face effects. Caption, 'Disappears' after 1 view, post vs send to

- id: `s0051`
- Flow: [Create / Camera with effects](flows.md#create--camera-with-effects)
- Patterns: Create & Edit
- Elements: Toolbar, Text Field, Button, Icon Button

<img src="screens/s0051.webp" alt="Photo editor" width="280">

<a id="s0052"></a>

## 52. Effect applied: kaleidoscope

Effects render on the device in about a second

- id: `s0052`
- Flow: [Create / Camera with effects](flows.md#create--camera-with-effects)
- Patterns: Create & Edit
- Elements: Carousel, Tabs, Icon Button

<img src="screens/s0052.webp" alt="Effect applied: kaleidoscope" width="280">

<a id="s0053"></a>

## 53. Effect applied: face stickers

Face-tracked stickers (stars and moons across the cheeks)

- id: `s0053`
- Flow: [Create / Camera with effects](flows.md#create--camera-with-effects)
- Patterns: Create & Edit
- Elements: Carousel, Tabs

<img src="screens/s0053.webp" alt="Effect applied: face stickers" width="280">

<a id="s0054"></a>

## 54. Scene effects (failed render)

Scene backgrounds (clouds, XP hills, LOCK IN, passport...). The clouds scene failed to render and shows a retry icon

- id: `s0054`
- Flow: [Create / Camera with effects](flows.md#create--camera-with-effects)
- Patterns: Create & Edit, Error
- Elements: Carousel, Tabs

<img src="screens/s0054.webp" alt="Scene effects (failed render)" width="280">

<a id="s0055"></a>

## 55. Distortion: fly eye

Distortion tab: fly-eye split, fisheye, squash and stretch, big head

- id: `s0055`
- Flow: [Create / Camera with effects](flows.md#create--camera-with-effects)
- Patterns: Create & Edit
- Elements: Carousel, Tabs

<img src="screens/s0055.webp" alt="Distortion: fly eye" width="280">

<a id="s0056"></a>

## 56. Distortion: face squash

- id: `s0056`
- Flow: [Create / Camera with effects](flows.md#create--camera-with-effects)
- Patterns: Create & Edit
- Elements: Carousel, Tabs, Icon Button

<img src="screens/s0056.webp" alt="Distortion: face squash" width="280">

<a id="s0057"></a>

## 57. Stickers coming soon

Sticker tool is a placeholder: 'Coming soon: Add stickers'

- id: `s0057`
- Flow: [Create / Camera with effects](flows.md#create--camera-with-effects)
- Patterns: Feature Announcement
- Elements: Bottom Sheet, Illustration

<img src="screens/s0057.webp" alt="Stickers coming soon" width="280">

<a id="s0058"></a>

## 58. Snap view timer

Choose how long friends can view your snap: Off or 1 to 10 seconds, on a wheel

- id: `s0058`
- Flow: [Create / Camera with effects](flows.md#create--camera-with-effects)
- Patterns: Create & Edit
- Elements: Picker, Bottom Sheet, Icon Button

<img src="screens/s0058.webp" alt="Snap view timer" width="280">

<a id="s0059"></a>

## 59. Snap with text and effect

Text tool: fonts frenzy/Fancy/dots/Editorial/gothic, color, background, alignment

- id: `s0059`
- Flow: [Create / Camera with effects](flows.md#create--camera-with-effects)
- Patterns: Create & Edit
- Elements: Toolbar, Text Field, Button

<img src="screens/s0059.webp" alt="Snap with text and effect" width="280">

<a id="s0060"></a>

## 60. Send to

Recipients: only your own 'brain dump' until friends join

- id: `s0060`
- Flow: [Create / Camera with effects](flows.md#create--camera-with-effects)
- Patterns: Share
- Elements: Search Bar, List, Radio Button

<img src="screens/s0060.webp" alt="Send to" width="280">

<a id="s0061"></a>

## 61. Brain dump selected

- id: `s0061`
- Flow: [Create / Camera with effects](flows.md#create--camera-with-effects)
- Patterns: Share
- Elements: Search Bar, List, Avatar, Button

<img src="screens/s0061.webp" alt="Brain dump selected" width="280">

<a id="s0062"></a>

## 62. Chat with snap sent

Snaps show as a pink 'photo' bubble until opened. Composer: gallery, message, emoji, voice, plus the cat camera button

- id: `s0062`
- Flow: [Chat / Brain dump](flows.md#chat--brain-dump)
- Patterns: Chat
- Elements: Text Field, Icon Button, Floating Action Button

<img src="screens/s0062.webp" alt="Chat with snap sent" width="280">

<a id="s0063"></a>

## 63. Viewing a snap

Full-screen snap viewer with reply bar, reactions, voice and camera

- id: `s0063`
- Flow: [Chat / Brain dump](flows.md#chat--brain-dump)
- Patterns: Media Player, Chat
- Elements: Text Field, Icon Button

<img src="screens/s0063.webp" alt="Viewing a snap" width="280">

<a id="s0064"></a>

## 64. Chat with message and replay

After it's viewed the snap becomes a 'replay' chip; text messages are pink bubbles

- id: `s0064`
- Flow: [Chat / Brain dump](flows.md#chat--brain-dump)
- Patterns: Chat
- Elements: Text Field, Icon Button

<img src="screens/s0064.webp" alt="Chat with message and replay" width="280">

<a id="s0065"></a>

## 65. Open your daily pack drop

Daily ritual: a holographic foil pack with a scissors 'slide to open' control (bottom-left tab, red badge)

- id: `s0065`
- Flow: [Packs / Opening the daily pack drop](flows.md#packs--opening-the-daily-pack-drop)
- Patterns: Promotion, Achievement
- Elements: Slider, Illustration, Animation, Icon Button

<img src="screens/s0065.webp" alt="Open your daily pack drop" width="280">

<a id="s0066"></a>

## 66. Today's drop

Pack cards show plays (6.7M) and creator (liv); type 'game'; share, save, open pack

- id: `s0066`
- Flow: [Packs / Opening the daily pack drop](flows.md#packs--opening-the-daily-pack-drop)
- Patterns: Browse & Discover, Detail
- Elements: Card, Carousel, Button, Icon Button

<img src="screens/s0066.webp" alt="Today's drop" width="280">

<a id="s0067"></a>

## 67. Would You Rather pack

A pack opens as its own mini app (full-screen title, info, eject), CTA 'play with friends'

- id: `s0067`
- Flow: [Packs / Opening the daily pack drop](flows.md#packs--opening-the-daily-pack-drop)
- Patterns: Detail, Welcome
- Elements: Button, Icon Button

<img src="screens/s0067.webp" alt="Would You Rather pack" width="280">

<a id="s0068"></a>

## 68. Add pack to a chat

Packs live inside chats: pick a chat, start a new group, add friends or invite

- id: `s0068`
- Flow: [Packs / Opening the daily pack drop](flows.md#packs--opening-the-daily-pack-drop)
- Patterns: Share
- Elements: Bottom Sheet, Search Bar, List, Button

<img src="screens/s0068.webp" alt="Add pack to a chat" width="280">

<a id="s0069"></a>

## 69. Daily dilemma

Two halves to tap; day switcher (previous/today/next); posts 'today's would you rather dilemma is here!' to the chat

- id: `s0069`
- Flow: [Packs / Opening the daily pack drop](flows.md#packs--opening-the-daily-pack-drop)
- Patterns: Quiz & Assessment
- Elements: Segmented Control, Button, Icon Button

<img src="screens/s0069.webp" alt="Daily dilemma" width="280">

<a id="s0070"></a>

## 70. Dilemma results (chat)

After voting: percentage split with voter avatars, emoji reactions per side, Chat/Global toggle, post to feed, another chat, write your own

- id: `s0070`
- Flow: [Packs / Opening the daily pack drop](flows.md#packs--opening-the-daily-pack-drop)
- Patterns: Quiz & Assessment, Success
- Elements: Stat, Segmented Control, Button, Avatar

<img src="screens/s0070.webp" alt="Dilemma results (chat)" width="280">

<a id="s0071"></a>

## 71. Dilemma results (global)

Global split across all players: 70% / 30%

- id: `s0071`
- Flow: [Packs / Opening the daily pack drop](flows.md#packs--opening-the-daily-pack-drop)
- Patterns: Quiz & Assessment, Progress & Stats
- Elements: Stat, Segmented Control, Button

<img src="screens/s0071.webp" alt="Dilemma results (global)" width="280">

<a id="s0072"></a>

## 72. Write your own dilemma

User-made dilemmas: type both sides, send to a chat

- id: `s0072`
- Flow: [Packs / Opening the daily pack drop](flows.md#packs--opening-the-daily-pack-drop)
- Patterns: Create & Edit
- Elements: Text Field, Button

<img src="screens/s0072.webp" alt="Write your own dilemma" width="280">

<a id="s0073"></a>

## 73. Drop: Raise a Little Pet

Collab pack, 4.8M plays, by liv (holiday theme): adopt a pet together in a chat

- id: `s0073`
- Flow: [Packs / Opening the daily pack drop](flows.md#packs--opening-the-daily-pack-drop)
- Patterns: Browse & Discover, Detail
- Elements: Carousel, Card, Button

<img src="screens/s0073.webp" alt="Drop: Raise a Little Pet" width="280">

<a id="s0074"></a>

## 74. Drop: Who's Most Likely To?

Quiz pack, 3.1M plays, by liv: vote on who in your chat is most likely to...

- id: `s0074`
- Flow: [Packs / Opening the daily pack drop](flows.md#packs--opening-the-daily-pack-drop)
- Patterns: Browse & Discover, Detail
- Elements: Carousel, Card, Button

<img src="screens/s0074.webp" alt="Drop: Who's Most Likely To?" width="280">

<a id="s0075"></a>

## 75. Next drop locked

After the three daily packs: a locked foil pack with a live countdown to the next drop (about 15.5h)

- id: `s0075`
- Flow: [Packs / Opening the daily pack drop](flows.md#packs--opening-the-daily-pack-drop)
- Patterns: Browse & Discover, Empty State
- Elements: Illustration, Timer, Button

<img src="screens/s0075.webp" alt="Next drop locked" width="280">

<a id="s0076"></a>

## 76. Pack detail: Spill

Pack page: creator, plays (5.1M), saves (8.4K), description, 41 comments, share/save/open

- id: `s0076`
- Flow: [Packs / Browsing the pack store](flows.md#packs--browsing-the-pack-store)
- Patterns: Detail
- Elements: Hero Image, Avatar, Stat, Button, Icon Button

<img src="screens/s0076.webp" alt="Pack detail: Spill" width="280">

<a id="s0077"></a>

## 77. Pack store

Packs tab: '+ new' to create a pack, category chips, next-drop countdown, latest drop row, numbered trending chart (1 Spill 5.1M, 2 hype 5.4M)

- id: `s0077`
- Flow: [Packs / Browsing the pack store](flows.md#packs--browsing-the-pack-store)
- Patterns: Browse & Discover
- Elements: Chip, Card, Carousel, Timer, Button

<img src="screens/s0077.webp" alt="Pack store" width="280">

<a id="s0078"></a>

## 78. Spill: how to play 1/3

Pick a prompt or get asked to spill: question lists or photos to share

- id: `s0078`
- Flow: [Packs / Playing Spill](flows.md#packs--playing-spill)
- Patterns: Walkthrough
- Elements: Card, Button

<img src="screens/s0078.webp" alt="Spill: how to play 1/3" width="280">

<a id="s0079"></a>

## 79. Spill: how to play 2/3

Answer at least 5 questions, one at a time, skip any

- id: `s0079`
- Flow: [Packs / Playing Spill](flows.md#packs--playing-spill)
- Patterns: Walkthrough
- Elements: Animation, Button

<img src="screens/s0079.webp" alt="Spill: how to play 2/3" width="280">

<a id="s0080"></a>

## 80. Spill: how to play 3/3

Tag friends, then spill on feed: posted to Catch Up, tagged friends get asked to spill back (built-in viral loop)

- id: `s0080`
- Flow: [Packs / Playing Spill](flows.md#packs--playing-spill)
- Patterns: Walkthrough
- Elements: Card, Avatar, Button

<img src="screens/s0080.webp" alt="Spill: how to play 3/3" width="280">

<a id="s0081"></a>

## 81. Get to know me prompt

10 numbered questions, answer at least 5 to spill

- id: `s0081`
- Flow: [Packs / Playing Spill](flows.md#packs--playing-spill)
- Patterns: Detail, Quiz & Assessment
- Elements: List, Button

<img src="screens/s0081.webp" alt="Get to know me prompt" width="280">

<a id="s0082"></a>

## 82. Answering a question

One question at a time with up/down arrows and skip; the next question peeks in below

- id: `s0082`
- Flow: [Packs / Playing Spill](flows.md#packs--playing-spill)
- Patterns: Form, Quiz & Assessment
- Elements: Text Area, Keyboard, Icon Button

<img src="screens/s0082.webp" alt="Answering a question" width="280">

<a id="s0083"></a>

## 83. Answers checklist (5 of 10)

Overview of answered and skipped questions; 'keep going' or 'next' once 5 are answered

- id: `s0083`
- Flow: [Packs / Playing Spill](flows.md#packs--playing-spill)
- Patterns: Progress & Stats, Quiz & Assessment
- Elements: List, Checkbox, Button

<img src="screens/s0083.webp" alt="Answers checklist (5 of 10)" width="280">

<a id="s0084"></a>

## 84. Decorate your spill card

Answers become a shareable card with a 'spill yours too' footer; pick a card color

- id: `s0084`
- Flow: [Packs / Playing Spill](flows.md#packs--playing-spill)
- Patterns: Create & Edit
- Elements: Card, Selectable Option, Button

<img src="screens/s0084.webp" alt="Decorate your spill card" width="280">

<a id="s0085"></a>

## 85. Who else spills? (no friends)

Tag friends to spill back; with none: 'No friends yet', invite friends, 'spill yours anyway'

- id: `s0085`
- Flow: [Packs / Playing Spill](flows.md#packs--playing-spill)
- Patterns: Share, Empty State
- Elements: Button

<img src="screens/s0085.webp" alt="Who else spills? (no friends)" width="280">

<a id="s0086"></a>

## 86. Ready to spill

Final preview of the blue card; 'spill it to the feed' posts to Catch Up

- id: `s0086`
- Flow: [Packs / Playing Spill](flows.md#packs--playing-spill)
- Patterns: Confirmation
- Elements: Card, Button

<img src="screens/s0086.webp" alt="Ready to spill" width="280">

<a id="s0087"></a>

## 87. Spilled!

Celebration screen: 'spilled' on your feed; show on status, done, see your spill

- id: `s0087`
- Flow: [Packs / Playing Spill](flows.md#packs--playing-spill)
- Patterns: Success
- Elements: Card, Animation, Button

<img src="screens/s0087.webp" alt="Spilled!" width="280">

<a id="s0088"></a>

## 88. Your spill post

Posted spill: react or comment, show on status, send to a chat

- id: `s0088`
- Flow: [Packs / Playing Spill](flows.md#packs--playing-spill)
- Patterns: Detail
- Elements: Card, Button, Icon Button

<img src="screens/s0088.webp" alt="Your spill post" width="280">

<a id="s0089"></a>

## 89. Catch up feed (empty)

Friends-only feed: 'more social, less media. no ads, no doomscrolling'. Status bubble 'on your mind...'; the main button becomes a sparkle here. Your own spill doesn't show without friends

- id: `s0089`
- Flow: [Feed / Catch up](flows.md#feed--catch-up)
- Patterns: Feed, Empty State
- Elements: Avatar, Tooltip, Button, Tab Bar, Floating Action Button

<img src="screens/s0089.webp" alt="Catch up feed (empty)" width="280">

<a id="s0090"></a>

## 90. Status composer

24h status visible to friends: text, emoji/sticker/GIF, plus song, show and location chips

- id: `s0090`
- Flow: [Feed / Catch up](flows.md#feed--catch-up)
- Patterns: Create & Edit
- Elements: Text Field, Search Bar, Grid, Tabs, Icon Button

<img src="screens/s0090.webp" alt="Status composer" width="280">

<a id="s0091"></a>

## 91. Status with emoji and color

Pick a bubble color; share goes live for 24h

- id: `s0091`
- Flow: [Feed / Catch up](flows.md#feed--catch-up)
- Patterns: Create & Edit
- Elements: Text Field, Selectable Option, Keyboard, Button

<img src="screens/s0091.webp" alt="Status with emoji and color" width="280">

<a id="s0092"></a>

## 92. Status posted

Status shows as a colored bubble on your avatar at the top of the feed

- id: `s0092`
- Flow: [Feed / Catch up](flows.md#feed--catch-up)
- Patterns: Feed, Success
- Elements: Avatar, Tooltip

<img src="screens/s0092.webp" alt="Status posted" width="280">

<a id="s0093"></a>

## 93. Feed post: pick photos

Sparkle on the feed opens a multi-select picker (up to 20) with a camera shortcut

- id: `s0093`
- Flow: [Feed / Catch up](flows.md#feed--catch-up)
- Patterns: Create & Edit
- Elements: Grid, Button, Icon Button

<img src="screens/s0093.webp" alt="Feed post: pick photos" width="280">

<a id="s0094"></a>

## 94. Feed post composer

Feed post: same editor tools (text, stickers, draw, filters), caption, 'Add to profile' toggle on by default

- id: `s0094`
- Flow: [Feed / Catch up](flows.md#feed--catch-up)
- Patterns: Create & Edit
- Elements: Text Field, Switch, Toolbar, Button

<img src="screens/s0094.webp" alt="Feed post composer" width="280">

<a id="s0095"></a>

## 95. Post on the feed

'Posted' toast; post appears in catchup with caption and photo

- id: `s0095`
- Flow: [Feed / Catch up](flows.md#feed--catch-up)
- Patterns: Feed, Success
- Elements: Toast, Card, Avatar

<img src="screens/s0095.webp" alt="Post on the feed" width="280">

<a id="s0096"></a>

## 96. Public profile

Profile shows status bubble, name in chosen font and color, join month, zodiac (from birthday) and age chips, posts grid and friends tab

- id: `s0096`
- Flow: [Profile / Own profile](flows.md#profile--own-profile)
- Patterns: Profile
- Elements: Avatar, Chip, Tabs, Grid, Floating Action Button

<img src="screens/s0096.webp" alt="Public profile" width="280">

<a id="s0097"></a>

## 97. Account hub

Name in your font, @rofi26, view/edit profile, friend requests, notifications (empty), invite pill with red dot, settings

- id: `s0097`
- Flow: [Profile / Own profile](flows.md#profile--own-profile)
- Patterns: Profile, Inbox & Notifications
- Elements: Avatar, Button, Icon Button, List

<img src="screens/s0097.webp" alt="Account hub" width="280">

<a id="s0098"></a>

## 98. Settings

Top banner 'Get XTRA: invite friends for more features' (referral-unlocked tier). Sections: general (appearance, chats, edit profile, packs), permissions, account

- id: `s0098`
- Flow: [Settings / XTRA and settings](flows.md#settings--xtra-and-settings)
- Patterns: Settings
- Elements: List, Banner, Section Header

<img src="screens/s0098.webp" alt="Settings" width="280">

<a id="s0099"></a>

## 99. XTRA: Power

Referral paywall: each card 'unlocks when friend joins' (needs real sign-ups, unlike the onboarding gate). Power: replay snaps and more. 'only invites sent after you joined frenzy count'

- id: `s0099`
- Flow: [Settings / XTRA and settings](flows.md#settings--xtra-and-settings)
- Patterns: Invite & Referral, Paywall
- Elements: Carousel, Card, Progress Ring, Button

<img src="screens/s0099.webp" alt="XTRA: Power" width="280">

<a id="s0100"></a>

## 100. XTRA: Personalize

Personalize: supersize your messages, special status effects

- id: `s0100`
- Flow: [Settings / XTRA and settings](flows.md#settings--xtra-and-settings)
- Patterns: Invite & Referral, Paywall
- Elements: Carousel, Card

<img src="screens/s0100.webp" alt="XTRA: Personalize" width="280">

<a id="s0101"></a>

## 101. XTRA: Play

Play: unlimited pack upgrades (Packs Xtra). Three tiers in all: Power, Personalize, Play

- id: `s0101`
- Flow: [Settings / XTRA and settings](flows.md#settings--xtra-and-settings)
- Patterns: Invite & Referral, Paywall
- Elements: Carousel, Card

<img src="screens/s0101.webp" alt="XTRA: Play" width="280">

<a id="s0102"></a>

## 102. Catch up in dark mode

Full dark theme (Settings > Appearance: System/Light/Dark)

- id: `s0102`
- Flow: [Settings / Dark mode](flows.md#settings--dark-mode)
- Patterns: Feed
- Elements: Card, Avatar, Tab Bar, Floating Action Button

<img src="screens/s0102.webp" alt="Catch up in dark mode" width="280">

<a id="s0103"></a>

## 103. Friends in dark mode

- id: `s0103`
- Flow: [Settings / Dark mode](flows.md#settings--dark-mode)
- Patterns: Home
- Elements: List, Card, Tab Bar, Floating Action Button

<img src="screens/s0103.webp" alt="Friends in dark mode" width="280">

<a id="s0104"></a>

## 104. New chat

New chat sheet: new group, add friends, invite; with no friends it pushes 'Looking for someone? Invite friends to frenzy'

- id: `s0104`
- Flow: [Chat / Starting a new chat](flows.md#chat--starting-a-new-chat)
- Patterns: Chat, Empty State
- Elements: Search Bar, Button, Card

<img src="screens/s0104.webp" alt="New chat" width="280">

<a id="s0105"></a>

## 105. New group: add members (empty)

Groups need friends; with none the member list is blank

- id: `s0105`
- Flow: [Chat / Starting a new chat](flows.md#chat--starting-a-new-chat)
- Patterns: Chat, Empty State
- Elements: Search Bar

<img src="screens/s0105.webp" alt="New group: add members (empty)" width="280">
