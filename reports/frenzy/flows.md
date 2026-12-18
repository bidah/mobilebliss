# frenzy - friends only: flows

24 flows, 3 with a recording. Each lists its screens in order. The written report is on [mobilebliss.io](https://www.mobilebliss.io/report/frenzy).

- [Onboarding](#onboarding)
  - [Signing up](#onboarding--signing-up)
  - [Personalising the profile](#onboarding--personalising-the-profile)
  - [Learning how frenzy works](#onboarding--learning-how-frenzy-works)
  - [Finding friends](#onboarding--finding-friends)
  - [Invite wall](#onboarding--invite-wall)
- [Home](#home)
  - [Friends list](#home--friends-list)
- [Create](#create)
  - [Camera with effects](#create--camera-with-effects)
- [Chat](#chat)
  - [Brain dump](#chat--brain-dump)
  - [Starting a new chat](#chat--starting-a-new-chat)
- [Packs](#packs)
  - [Opening the daily pack drop](#packs--opening-the-daily-pack-drop)
  - [Browsing the pack store](#packs--browsing-the-pack-store)
  - [Playing Spill](#packs--playing-spill)
- [Feed](#feed)
  - [Catch up](#feed--catch-up)
- [Profile](#profile)
  - [Own profile](#profile--own-profile)
- [Settings](#settings)
  - [XTRA and settings](#settings--xtra-and-settings)
  - [Dark mode](#settings--dark-mode)

<a id="onboarding"></a>

## Onboarding

- id: `onboarding`
- Recording: [flows/onboarding.mp4](flows/onboarding.mp4) (76.6s)
- Branches: [Signing up](#onboarding--signing-up), [Personalising the profile](#onboarding--personalising-the-profile), [Learning how frenzy works](#onboarding--learning-how-frenzy-works), [Finding friends](#onboarding--finding-friends), [Invite wall](#onboarding--invite-wall)

1. [Notification priming](screens.md#s0001) (`s0001`): Custom pre-prompt is the very first screen, before any welcome; the allow button has an animated glow
2. [Notification permission](screens.md#s0002) (`s0002`)
3. [Are you ready](screens.md#s0003) (`s0003`): Black screen with a flash warning before an intro animation
4. [Manifesto intro](screens.md#s0004) (`s0004`): Auto-playing manifesto video: 'social media is dead'. Play and sound toggles sit top left
5. [Enter phone number](screens.md#s0005) (`s0005`): Sign-up is phone number only. 'frenzy is early access' sits above the field; the manifesto ends on MORE SOCIAL LESS MEDIA
6. [Country picker](screens.md#s0006) (`s0006`)
7. [Enter your phone number](screens.md#s0007) (`s0007`): 'you've got early access' under the title; no keyboard shown on the cloud device
8. [Country search](screens.md#s0008) (`s0008`)

<a id="onboarding--signing-up"></a>

## Onboarding / Signing up

- id: `onboarding--signing-up`
- Recording: [flows/onboarding--signing-up.mp4](flows/onboarding--signing-up.mp4) (65.1s)
- Part of: [Onboarding](#onboarding)

1. [Phone number filled](screens.md#s0009) (`s0009`): A valid US number turns 'get me in' pink; the field formats it as you type
2. [Verify your number](screens.md#s0010) (`s0010`): Six-digit SMS code; resend unlocks after 60 seconds
3. [Got an invite or code](screens.md#s0011) (`s0011`): Right after phone verification: 'frenzy is invite-only', but there is a way in without a code
4. [You got early access](screens.md#s0012) (`s0012`): After 'checking capacity', a holographic invite-only ticket flashes YOU'RE IN and lands in a sheet, even without an invite code
5. [When is your birthday](screens.md#s0013) (`s0013`): Age gate right after access: 'we need to check you're old enough to be here'; the wheel starts exactly 18 years back
6. [Birthday set](screens.md#s0015) (`s0015`): A valid date unlocks the pink arrow and adds a star-sign line ('sagittarius · never on schedule, but always on time')
7. [What's your name](screens.md#s0016) (`s0016`)

<a id="onboarding--personalising-the-profile"></a>

## Onboarding / Personalising the profile

- id: `onboarding--personalising-the-profile`
- Recording: [flows/onboarding--personalising-the-profile.mp4](flows/onboarding--personalising-the-profile.mp4) (91.9s)
- Part of: [Onboarding](#onboarding)

1. [Choose a profile font](screens.md#s0017) (`s0017`): Your name rendered in 10+ display fonts (Classic, Rounded, Bold, Gothic Lo-fi, Dots, Fancy, Comic, Broken...); can be changed later
2. [Choose a profile font (scrolled)](screens.md#s0018) (`s0018`): 18 fonts in all (Geometric, Stencil, Pixel, Heavy, Mono, Scribble, Gothic, Editorial, Puff, Western...). Each font gives the name a one-line vibe: Bold = 'impossible to ignore'
3. [Claim your username](screens.md#s0019) (`s0019`)
4. [Username taken](screens.md#s0020) (`s0020`): Live availability check while typing: 'that one's taken'
5. [Username available](screens.md#s0021) (`s0021`): Available: a check mark and 'ok that's a good one'; the arrow turns pink
6. [Add a photo of you](screens.md#s0022) (`s0022`): Profile photo step with an animated cut-out example; no skip button
7. [Photo source options](screens.md#s0023) (`s0023`)
8. [Profile photo preview (no face warning)](screens.md#s0024) (`s0024`): After cropping, a photo with no detected face gets 'replace photo' or 'continue anyway'. Real face photos were dropped silently ('photo too small')

<a id="onboarding--learning-how-frenzy-works"></a>

## Onboarding / Learning how frenzy works

- id: `onboarding--learning-how-frenzy-works`
- Recording: none
- Part of: [Onboarding](#onboarding)

1. [How frenzy works: create spaces](screens.md#s0025) (`s0025`): Interactive tutorial: drag friend bubbles into the dashed square to build a space
2. [Space created: full frenzy gang](screens.md#s0026) (`s0026`): All three friends dragged in: the space gets a name and a gradient
3. [How frenzy works: try packs together](screens.md#s0028) (`s0028`): Packs are shareable activities in a swipeable carousel: Raise a Little Pet (Collab, 1.3M plays), Runway Rivals (Games, 527K)
4. [How frenzy works: unleash group chaos](screens.md#s0029) (`s0029`): Each tap drops a chat moment: a Cup pong game card, an AI image ('would you love me if i were a worm' from luke), stickers falling with physics
5. [How frenzy works: share with your people](screens.md#s0030) (`s0030`): Last tutorial step: post a photo made with a pack ('Outfit of the day') to your friends

<a id="onboarding--finding-friends"></a>

## Onboarding / Finding friends

- id: `onboarding--finding-friends`
- Recording: none
- Part of: [Onboarding](#onboarding)

1. [Find your friends (contacts priming)](screens.md#s0031) (`s0031`): Your avatar in the middle with friend bubbles orbiting; only option is 'allow contacts'
2. [Fake system dialog: allow contacts](screens.md#s0032) (`s0032`): Custom dialog styled like the iOS permission alert, with a glowing 'find friends' button, shown before the real system prompt
3. [System contacts permission](screens.md#s0033) (`s0033`): Real iOS prompt lines up exactly with the fake one before it (same layout, 'Continue' where 'find friends' was)
4. [iOS contacts access choice](screens.md#s0034) (`s0034`): iOS 18+ limited-access sheet: Select Contacts or Share All (this phone has 0)
5. [No friends here yet](screens.md#s0035) (`s0035`): With no contacts on frenzy: 'you're early... we'll let you know when they show up'

<a id="onboarding--invite-wall"></a>

## Onboarding / Invite wall

- id: `onboarding--invite-wall`
- Recording: none
- Part of: [Onboarding](#onboarding)

1. [Who gets your invites?](screens.md#s0036) (`s0036`): The invite gate: a stack of holographic 'ADMIT ONE / YOU'RE IN' tickets with your avatar as 'invited you'; frenzy is invite-only
2. [Invite 5 friends to get early access](screens.md#s0037) (`s0037`): Hard gate: 5 ticket slots fill as you add contacts; counter top right (0); no skip button
3. [Invite wall menu](screens.md#s0038) (`s0038`): Menu: help, why 5 friends?, edit profile. No skip or log out
4. [Why do I need to invite 5 friends?](screens.md#s0039) (`s0039`): 'frenzy is friends only. no influencers, no brands, no ads... connection doesn't work without friends!'
5. [Invite a number directly](screens.md#s0040) (`s0040`): Typing a phone number into contact search offers 'Invite <number> via' Share Link or Messages
6. [Invite share sheet](screens.md#s0041) (`s0041`): Shared invite preview: 'Rodrigo got you in' with the frenzy cat icon, frenzyapp.com
7. [First invite counted (1/5)](screens.md#s0042) (`s0042`): Just copying the share link fills a slot: the counter goes 0 -> 1/5 with no proof the invite was sent or accepted
8. [Second invite counted (2/5)](screens.md#s0043) (`s0043`): Each copied link fills a slot with a random cat avatar and the number
9. [Third invite counted (3/5)](screens.md#s0044) (`s0044`)
10. [Fourth invite counted (4/5)](screens.md#s0045) (`s0045`): Invites persist after relaunching the app; relaunching does not skip the gate
11. [Gate unlocked (5/5)](screens.md#s0046) (`s0046`): At 5 invites the counter turns into a pink 'next' button; a 6th slot appears to keep inviting

<a id="home"></a>

## Home

- id: `home`
- Recording: none
- Branches: [Friends list](#home--friends-list)



<a id="home--friends-list"></a>

## Home / Friends list

- id: `home--friends-list`
- Recording: none
- Part of: [Home](#home)

1. [Friends (home)](screens.md#s0047) (`s0047`): Home is a friends list: your own 'brain dump' space on top, a shimmering 'Invite friends / refer for more features' card, tab bar with a giant pink cat button

<a id="create"></a>

## Create

- id: `create`
- Recording: none
- Branches: [Camera with effects](#create--camera-with-effects)



<a id="create--camera-with-effects"></a>

## Create / Camera with effects

- id: `create--camera-with-effects`
- Recording: none
- Part of: [Create](#create)

1. [Camera with effects](screens.md#s0048) (`s0048`): Cat button opens a camera; effect packs in a strip below (recents, effects, appearance, scene). Camera access is primed inline
2. [Appearance effects](screens.md#s0049) (`s0049`): Face filters such as dog ears and cat ears; categories also include scene and distortion
3. [Photo library full access prompt](screens.md#s0050) (`s0050`): Asks for full library access the first time you pick a photo in the editor
4. [Photo editor](screens.md#s0051) (`s0051`): Right toolbar: resize, timer, text, sticker, draw, face effects. Caption, 'Disappears' after 1 view, post vs send to
5. [Effect applied: kaleidoscope](screens.md#s0052) (`s0052`): Effects render on the device in about a second
6. [Effect applied: face stickers](screens.md#s0053) (`s0053`): Face-tracked stickers (stars and moons across the cheeks)
7. [Scene effects (failed render)](screens.md#s0054) (`s0054`): Scene backgrounds (clouds, XP hills, LOCK IN, passport...). The clouds scene failed to render and shows a retry icon
8. [Distortion: fly eye](screens.md#s0055) (`s0055`): Distortion tab: fly-eye split, fisheye, squash and stretch, big head
9. [Distortion: face squash](screens.md#s0056) (`s0056`)
10. [Stickers coming soon](screens.md#s0057) (`s0057`): Sticker tool is a placeholder: 'Coming soon: Add stickers'
11. [Snap view timer](screens.md#s0058) (`s0058`): Choose how long friends can view your snap: Off or 1 to 10 seconds, on a wheel
12. [Snap with text and effect](screens.md#s0059) (`s0059`): Text tool: fonts frenzy/Fancy/dots/Editorial/gothic, color, background, alignment
13. [Send to](screens.md#s0060) (`s0060`): Recipients: only your own 'brain dump' until friends join
14. [Brain dump selected](screens.md#s0061) (`s0061`)

<a id="chat"></a>

## Chat

- id: `chat`
- Recording: none
- Branches: [Brain dump](#chat--brain-dump), [Starting a new chat](#chat--starting-a-new-chat)



<a id="chat--brain-dump"></a>

## Chat / Brain dump

- id: `chat--brain-dump`
- Recording: none
- Part of: [Chat](#chat)

1. [Chat with snap sent](screens.md#s0062) (`s0062`): Snaps show as a pink 'photo' bubble until opened. Composer: gallery, message, emoji, voice, plus the cat camera button
2. [Viewing a snap](screens.md#s0063) (`s0063`): Full-screen snap viewer with reply bar, reactions, voice and camera
3. [Chat with message and replay](screens.md#s0064) (`s0064`): After it's viewed the snap becomes a 'replay' chip; text messages are pink bubbles

<a id="chat--starting-a-new-chat"></a>

## Chat / Starting a new chat

- id: `chat--starting-a-new-chat`
- Recording: none
- Part of: [Chat](#chat)

1. [New chat](screens.md#s0104) (`s0104`): New chat sheet: new group, add friends, invite; with no friends it pushes 'Looking for someone? Invite friends to frenzy'
2. [New group: add members (empty)](screens.md#s0105) (`s0105`): Groups need friends; with none the member list is blank

<a id="packs"></a>

## Packs

- id: `packs`
- Recording: none
- Branches: [Opening the daily pack drop](#packs--opening-the-daily-pack-drop), [Browsing the pack store](#packs--browsing-the-pack-store), [Playing Spill](#packs--playing-spill)



<a id="packs--opening-the-daily-pack-drop"></a>

## Packs / Opening the daily pack drop

- id: `packs--opening-the-daily-pack-drop`
- Recording: none
- Part of: [Packs](#packs)

1. [Open your daily pack drop](screens.md#s0065) (`s0065`): Daily ritual: a holographic foil pack with a scissors 'slide to open' control (bottom-left tab, red badge)
2. [Today's drop](screens.md#s0066) (`s0066`): Pack cards show plays (6.7M) and creator (liv); type 'game'; share, save, open pack
3. [Would You Rather pack](screens.md#s0067) (`s0067`): A pack opens as its own mini app (full-screen title, info, eject), CTA 'play with friends'
4. [Add pack to a chat](screens.md#s0068) (`s0068`): Packs live inside chats: pick a chat, start a new group, add friends or invite
5. [Daily dilemma](screens.md#s0069) (`s0069`): Two halves to tap; day switcher (previous/today/next); posts 'today's would you rather dilemma is here!' to the chat
6. [Dilemma results (chat)](screens.md#s0070) (`s0070`): After voting: percentage split with voter avatars, emoji reactions per side, Chat/Global toggle, post to feed, another chat, write your own
7. [Dilemma results (global)](screens.md#s0071) (`s0071`): Global split across all players: 70% / 30%
8. [Write your own dilemma](screens.md#s0072) (`s0072`): User-made dilemmas: type both sides, send to a chat
9. [Drop: Raise a Little Pet](screens.md#s0073) (`s0073`): Collab pack, 4.8M plays, by liv (holiday theme): adopt a pet together in a chat
10. [Drop: Who's Most Likely To?](screens.md#s0074) (`s0074`): Quiz pack, 3.1M plays, by liv: vote on who in your chat is most likely to...
11. [Next drop locked](screens.md#s0075) (`s0075`): After the three daily packs: a locked foil pack with a live countdown to the next drop (about 15.5h)

<a id="packs--browsing-the-pack-store"></a>

## Packs / Browsing the pack store

- id: `packs--browsing-the-pack-store`
- Recording: none
- Part of: [Packs](#packs)

1. [Pack detail: Spill](screens.md#s0076) (`s0076`): Pack page: creator, plays (5.1M), saves (8.4K), description, 41 comments, share/save/open
2. [Pack store](screens.md#s0077) (`s0077`): Packs tab: '+ new' to create a pack, category chips, next-drop countdown, latest drop row, numbered trending chart (1 Spill 5.1M, 2 hype 5.4M)

<a id="packs--playing-spill"></a>

## Packs / Playing Spill

- id: `packs--playing-spill`
- Recording: none
- Part of: [Packs](#packs)

1. [Spill: how to play 1/3](screens.md#s0078) (`s0078`): Pick a prompt or get asked to spill: question lists or photos to share
2. [Spill: how to play 2/3](screens.md#s0079) (`s0079`): Answer at least 5 questions, one at a time, skip any
3. [Spill: how to play 3/3](screens.md#s0080) (`s0080`): Tag friends, then spill on feed: posted to Catch Up, tagged friends get asked to spill back (built-in viral loop)
4. [Get to know me prompt](screens.md#s0081) (`s0081`): 10 numbered questions, answer at least 5 to spill
5. [Answering a question](screens.md#s0082) (`s0082`): One question at a time with up/down arrows and skip; the next question peeks in below
6. [Answers checklist (5 of 10)](screens.md#s0083) (`s0083`): Overview of answered and skipped questions; 'keep going' or 'next' once 5 are answered
7. [Decorate your spill card](screens.md#s0084) (`s0084`): Answers become a shareable card with a 'spill yours too' footer; pick a card color
8. [Who else spills? (no friends)](screens.md#s0085) (`s0085`): Tag friends to spill back; with none: 'No friends yet', invite friends, 'spill yours anyway'
9. [Ready to spill](screens.md#s0086) (`s0086`): Final preview of the blue card; 'spill it to the feed' posts to Catch Up
10. [Spilled!](screens.md#s0087) (`s0087`): Celebration screen: 'spilled' on your feed; show on status, done, see your spill
11. [Your spill post](screens.md#s0088) (`s0088`): Posted spill: react or comment, show on status, send to a chat

<a id="feed"></a>

## Feed

- id: `feed`
- Recording: none
- Branches: [Catch up](#feed--catch-up)



<a id="feed--catch-up"></a>

## Feed / Catch up

- id: `feed--catch-up`
- Recording: none
- Part of: [Feed](#feed)

1. [Catch up feed (empty)](screens.md#s0089) (`s0089`): Friends-only feed: 'more social, less media. no ads, no doomscrolling'. Status bubble 'on your mind...'; the main button becomes a sparkle here. Your own spill doesn't show without friends
2. [Status composer](screens.md#s0090) (`s0090`): 24h status visible to friends: text, emoji/sticker/GIF, plus song, show and location chips
3. [Status with emoji and color](screens.md#s0091) (`s0091`): Pick a bubble color; share goes live for 24h
4. [Status posted](screens.md#s0092) (`s0092`): Status shows as a colored bubble on your avatar at the top of the feed
5. [Feed post: pick photos](screens.md#s0093) (`s0093`): Sparkle on the feed opens a multi-select picker (up to 20) with a camera shortcut
6. [Feed post composer](screens.md#s0094) (`s0094`): Feed post: same editor tools (text, stickers, draw, filters), caption, 'Add to profile' toggle on by default
7. [Post on the feed](screens.md#s0095) (`s0095`): 'Posted' toast; post appears in catchup with caption and photo

<a id="profile"></a>

## Profile

- id: `profile`
- Recording: none
- Branches: [Own profile](#profile--own-profile)



<a id="profile--own-profile"></a>

## Profile / Own profile

- id: `profile--own-profile`
- Recording: none
- Part of: [Profile](#profile)

1. [Public profile](screens.md#s0096) (`s0096`): Profile shows status bubble, name in chosen font and color, join month, zodiac (from birthday) and age chips, posts grid and friends tab
2. [Account hub](screens.md#s0097) (`s0097`): Name in your font, @rofi26, view/edit profile, friend requests, notifications (empty), invite pill with red dot, settings

<a id="settings"></a>

## Settings

- id: `settings`
- Recording: none
- Branches: [XTRA and settings](#settings--xtra-and-settings), [Dark mode](#settings--dark-mode)



<a id="settings--xtra-and-settings"></a>

## Settings / XTRA and settings

- id: `settings--xtra-and-settings`
- Recording: none
- Part of: [Settings](#settings)

1. [Settings](screens.md#s0098) (`s0098`): Top banner 'Get XTRA: invite friends for more features' (referral-unlocked tier). Sections: general (appearance, chats, edit profile, packs), permissions, account
2. [XTRA: Power](screens.md#s0099) (`s0099`): Referral paywall: each card 'unlocks when friend joins' (needs real sign-ups, unlike the onboarding gate). Power: replay snaps and more. 'only invites sent after you joined frenzy count'
3. [XTRA: Personalize](screens.md#s0100) (`s0100`): Personalize: supersize your messages, special status effects
4. [XTRA: Play](screens.md#s0101) (`s0101`): Play: unlimited pack upgrades (Packs Xtra). Three tiers in all: Power, Personalize, Play

<a id="settings--dark-mode"></a>

## Settings / Dark mode

- id: `settings--dark-mode`
- Recording: none
- Part of: [Settings](#settings)

1. [Catch up in dark mode](screens.md#s0102) (`s0102`): Full dark theme (Settings > Appearance: System/Light/Dark)
2. [Friends in dark mode](screens.md#s0103) (`s0103`)
