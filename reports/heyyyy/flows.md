# Heyyyy: flows

23 flows, 22 with a recording. Each lists its screens in order. The written report is on [mobilebliss.io](https://www.mobilebliss.io/report/heyyyy).

- [Onboarding](#onboarding)
- [Swipe](#swipe)
  - [Passing a character](#swipe--passing-a-character)
  - [Liking a character](#swipe--liking-a-character)
  - [Super liking](#swipe--super-liking)
- [Gem store](#gem-store)
  - [Claiming daily rewards](#gem-store--claiming-daily-rewards)
  - [Inviting a friend](#gem-store--inviting-a-friend)
- [Matches](#matches)
  - [Chatting with a character](#matches--chatting-with-a-character)
    - [Action menu](#matches--chatting-with-a-character--action-menu)
    - [Unlocking a voice note](#matches--chatting-with-a-character--unlocking-a-voice-note)
  - [Going on a date](#matches--going-on-a-date)
    - [Writing your own reply](#matches--going-on-a-date--writing-your-own-reply)
    - [Date result](#matches--going-on-a-date--date-result)
    - [Taking a date selfie](#matches--going-on-a-date--taking-a-date-selfie)
  - [Character profile](#matches--character-profile)
- [Explore](#explore)
  - [Community characters](#explore--community-characters)
  - [Category deck](#explore--category-deck)
- [Create](#create)
- [Profile](#profile)
  - [Settings](#profile--settings)

<a id="onboarding"></a>

## Onboarding

- id: `onboarding`
- Recording: [flows/onboarding.mp4](flows/onboarding.mp4) (22s)

1. [Splash (downloading update)](screens.md#s0001) (`s0001`): Wordmark + heart-eyes emoji; 18+ consent implied by continuing
2. [Welcome](screens.md#s0002) (`s0002`): Wordmark types itself out (hey -> heyyyy) while the emoji reacts; Google is the only sign-in option on Android
3. [AI fiction disclaimer](screens.md#s0003) (`s0003`): 'Before you fall in love…' — must acknowledge characters are fictional AI; shown over the swipe deck on first entry
4. [Notification priming (welcome back)](screens.md#s0004) (`s0004`): Soft ask before the OS prompt: 'Turn on notifications so you never miss a match or new message'
5. [Notification permission](screens.md#s0005) (`s0005`)

<a id="swipe"></a>

## Swipe

- id: `swipe`
- Recording: [flows/swipe.mp4](flows/swipe.mp4) (16.5s)
- Branches: [Passing a character](#swipe--passing-a-character), [Liking a character](#swipe--liking-a-character), [Super liking](#swipe--super-liking)

1. [Swipe deck](screens.md#s0006) (`s0006`): Tinder-style card: photo with story progress bars, name, trope chips, hook line, bio; Pass / Super Like / Like; gem balance chip in the header
2. [Swipe card (bio expanded)](screens.md#s0007) (`s0007`): Tapping the bio expands it over the photo; segment bar at top = photo gallery
3. [Swipe card (photo 1 of 3)](screens.md#s0008) (`s0008`): Tap left/right half of the photo to step through the 3-photo gallery (Tinder pattern)

<a id="swipe--passing-a-character"></a>

## Swipe / Passing a character

- id: `swipe--passing-a-character`
- Recording: [flows/swipe--passing-a-character.mp4](flows/swipe--passing-a-character.mp4) (4.7s)
- Part of: [Swipe](#swipe)

1. [Next card after pass](screens.md#s0009) (`s0009`)

<a id="swipe--liking-a-character"></a>

## Swipe / Liking a character

- id: `swipe--liking-a-character`
- Recording: [flows/swipe--liking-a-character.mp4](flows/swipe--liking-a-character.mp4) (4.8s)
- Part of: [Swipe](#swipe)

1. [Card after like](screens.md#s0010) (`s0010`): Right swipe: no instant match screen, card simply advances

<a id="swipe--super-liking"></a>

## Swipe / Super liking

- id: `swipe--super-liking`
- Recording: [flows/swipe--super-liking.mp4](flows/swipe--super-liking.mp4) (4s)
- Part of: [Swipe](#swipe)

1. [Super Like confirmation (70 gems)](screens.md#s0011) (`s0011`): Super Like = 70 gems for a guaranteed match; normal likes are free but not guaranteed

<a id="gem-store"></a>

## Gem store

- id: `gem-store`
- Recording: [flows/gem-store.mp4](flows/gem-store.mp4) (29.3s)
- Branches: [Claiming daily rewards](#gem-store--claiming-daily-rewards), [Inviting a friend](#gem-store--inviting-a-friend)

1. [Store](screens.md#s0012) (`s0012`): Gem hub: daily 5-gem claim, 5-day check-in boxes, invite reward, owned items (energy refill, date selfie), VIP upsell from $1.14/day
2. [Store (VIP plans)](screens.md#s0013) (`s0013`): VIP weekly $7.99 (was $17.99): +900 gems/wk, 30 daily gems vs 5, unlimited likes, 2x longer chats, unlimited sends (replies still capped per character). Monthly $19.99 (was $79.99): +4,000 gems/mo, 2 free custom characters/mo
3. [Store (3-month and annual plans)](screens.md#s0014) (`s0014`): 3-month $49.99 (was $249.99), annual $144.99 (was $966.49) 'Best option'; anchored 'per day' pricing
4. [Store (gem packs)](screens.md#s0015) (`s0015`): One-time offers (one per account): 5,000 gems $24.99 (was $99.99), 900 gems $7.99; regular: 400 gems $4.99, 1,000 gems $9.99
5. [Store (gem packs, scrolled)](screens.md#s0016) (`s0016`): Full pack ladder: 400/$4.99, 1,000/$9.99, 2,500/$19.99, 6,500/$49.99, 12,000/$89.99, 28,000/$199.99 'Max savings'; every price shown with a struck-through anchor

<a id="gem-store--claiming-daily-rewards"></a>

## Gem store / Claiming daily rewards

- id: `gem-store--claiming-daily-rewards`
- Recording: [flows/gem-store--claiming-daily-rewards.mp4](flows/gem-store--claiming-daily-rewards.mp4) (31.6s)
- Part of: [Gem store](#gem-store)

1. [Daily gems claimed (cooldown)](screens.md#s0017) (`s0017`): Balance 103 -> 108; claim button becomes a 24h countdown
2. [Gift box (tap to open)](screens.md#s0018) (`s0018`)
3. [Gift box (spinning)](screens.md#s0019) (`s0019`): Loot-box roulette: highlight cycles across 2/3/5 gems and an energy refill
4. [Gift box reward (3 gems)](screens.md#s0020) (`s0020`): Day-1 small box: won 3 gems; 'Reclamar' (Claim) to collect
5. [Check-in streak (day 1 claimed)](screens.md#s0021) (`s0021`): Balance 108 -> 111; streak flame; Day 2 and 4 are mystery rewards revealed that day

<a id="gem-store--inviting-a-friend"></a>

## Gem store / Inviting a friend

- id: `gem-store--inviting-a-friend`
- Recording: [flows/gem-store--inviting-a-friend.mp4](flows/gem-store--inviting-a-friend.mp4) (9.4s)
- Part of: [Gem store](#gem-store)

1. [Invite a friend](screens.md#s0022) (`s0022`): 100 gems each; invitee must enter code within 48h and finish a first 'date' within 7 days. Shows the account's real invite code

<a id="matches"></a>

## Matches

- id: `matches`
- Recording: [flows/matches.mp4](flows/matches.mp4) (4.1s)
- Branches: [Chatting with a character](#matches--chatting-with-a-character), [Going on a date](#matches--going-on-a-date), [Character profile](#matches--character-profile)

1. [Matches list](screens.md#s0023) (`s0023`): Each match shows relationship level (Nv 2) and last-message time; sort by recent or 'available first' (characters can be resting)

<a id="matches--chatting-with-a-character"></a>

## Matches / Chatting with a character

- id: `matches--chatting-with-a-character`
- Recording: [flows/matches--chatting-with-a-character.mp4](flows/matches--chatting-with-a-character.mp4) (45.5s)
- Part of: [Matches](#matches)
- Branches: [Action menu](#matches--chatting-with-a-character--action-menu), [Unlocking a voice note](#matches--chatting-with-a-character--unlocking-a-voice-note)

1. [Chat (Bianca)](screens.md#s0024) (`s0024`): iMessage-like thread; level/XP bar under the header (Nivel 2, 50 XP); online dot; '+' action menu; existing history from this account
2. [Chat (composing)](screens.md#s0026) (`s0026`)
3. [Chat (typing indicator)](screens.md#s0027) (`s0027`): Character 'typing…' bubble; send button turns into a spinner
4. [Chat (multi-message reply)](screens.md#s0028) (`s0028`): Character answers in several short bubbles, then proposes a plan; XP bar advances
5. [Date invitation card](screens.md#s0029) (`s0029`): 'Bianca planned a date for you': narrated scene + Skip / Enter the date; chat input is locked until you enter
6. [Chat after date (recap + paid voice note)](screens.md#s0037) (`s0037`): Date recap card in thread (Success, +40 XP, 8/10); then a voice message gated at 50 gems with a free 'view transcript'; floating heart button bottom-left

<a id="matches--chatting-with-a-character--action-menu"></a>

## Matches / Chatting with a character / Action menu

- id: `matches--chatting-with-a-character--action-menu`
- Recording: [flows/matches--chatting-with-a-character--action-menu.mp4](flows/matches--chatting-with-a-character--action-menu.mp4) (3.6s)
- Part of: [Matches / Chatting with a character](#matches--chatting-with-a-character)

1. [Chat action menu (gem prices)](screens.md#s0025) (`s0025`): Send image 15 gems; couple selfie 199 gems; ask for a date locked until relationship level 4

<a id="matches--chatting-with-a-character--unlocking-a-voice-note"></a>

## Matches / Chatting with a character / Unlocking a voice note

- id: `matches--chatting-with-a-character--unlocking-a-voice-note`
- Recording: [flows/matches--chatting-with-a-character--unlocking-a-voice-note.mp4](flows/matches--chatting-with-a-character--unlocking-a-voice-note.mp4) (3.9s)
- Part of: [Matches / Chatting with a character](#matches--chatting-with-a-character)

1. [Voice note transcript (free)](screens.md#s0038) (`s0038`): Transcript is free; hearing the voice costs 50 gems

<a id="matches--going-on-a-date"></a>

## Matches / Going on a date

- id: `matches--going-on-a-date`
- Recording: [flows/matches--going-on-a-date.mp4](flows/matches--going-on-a-date.mp4) (130.2s)
- Part of: [Matches](#matches)
- Branches: [Writing your own reply](#matches--going-on-a-date--writing-your-own-reply), [Date result](#matches--going-on-a-date--date-result), [Taking a date selfie](#matches--going-on-a-date--taking-a-date-selfie)

1. [Date scene 1 (narration)](screens.md#s0030) (`s0030`): Date = interactive story: title, 'Scene 1 of ~6' progress, narrated text, tap to continue
2. [Date choice](screens.md#s0031) (`s0031`): 'What will you do?': 3 scripted replies (flirty / curious / witty) + free-text option
3. [Date generating ('shaping this moment…')](screens.md#s0032) (`s0032`): Generation loader copy: 'dando forma a este momento…'
4. [Date final scene](screens.md#s0034) (`s0034`): Scene 6 of 6: 'Finish the date and find out how it went'

<a id="matches--going-on-a-date--writing-your-own-reply"></a>

## Matches / Going on a date / Writing your own reply

- id: `matches--going-on-a-date--writing-your-own-reply`
- Recording: [flows/matches--going-on-a-date--writing-your-own-reply.mp4](flows/matches--going-on-a-date--writing-your-own-reply.mp4) (9.3s)
- Part of: [Matches / Going on a date](#matches--going-on-a-date)

1. [Date free-text reply](screens.md#s0033) (`s0033`): Free-text answer inline under the suggested options; Cancel / Send

<a id="matches--going-on-a-date--date-result"></a>

## Matches / Going on a date / Date result

- id: `matches--going-on-a-date--date-result`
- Recording: [flows/matches--going-on-a-date--date-result.mp4](flows/matches--going-on-a-date--date-result.mp4) (14.2s)
- Part of: [Matches / Going on a date](#matches--going-on-a-date)

1. [Date result](screens.md#s0035) (`s0035`): Outcome tier + compatibility 8/10 + in-character letter; XP +40 toward relationship level; upsell: free date selfie (normally 199 gems in chat). Letter addresses the account's first name

<a id="matches--going-on-a-date--taking-a-date-selfie"></a>

## Matches / Going on a date / Taking a date selfie

- id: `matches--going-on-a-date--taking-a-date-selfie`
- Recording: [flows/matches--going-on-a-date--taking-a-date-selfie.mp4](flows/matches--going-on-a-date--taking-a-date-selfie.mp4) (4.3s)
- Part of: [Matches / Going on a date](#matches--going-on-a-date)

1. [Date selfie (choose your photo)](screens.md#s0036) (`s0036`): Date selfie composites the user's own photo with the character; needs a gallery upload

<a id="matches--character-profile"></a>

## Matches / Character profile

- id: `matches--character-profile`
- Recording: [flows/matches--character-profile.mp4](flows/matches--character-profile.mp4) (12.9s)
- Part of: [Matches](#matches)

1. [Character profile](screens.md#s0039) (`s0039`): Big photo, online state, level/XP, trope chips, hook + bio, 'Shared moments' memory log of past dates
2. [Character profile (scrolled)](screens.md#s0040) (`s0040`): Shared-moments memory, photo album (date photos), per-character 'Always narrate' toggle

<a id="explore"></a>

## Explore

- id: `explore`
- Recording: [flows/explore.mp4](flows/explore.mp4) (11.6s)
- Branches: [Community characters](#explore--community-characters), [Category deck](#explore--category-deck)

1. [Explore: Tropes](screens.md#s0041) (`s0041`): Romance-trope taxonomy as image tiles: slow burn, enemies to lovers, sunshine, lone wolf, protective, dark intensity, mystery, chaotic, flirty, romance
2. [Explore: Genres](screens.md#s0042) (`s0042`)
3. [Explore: Community](screens.md#s0043) (`s0043`): UGC: your characters, most popular community characters, + create new

<a id="explore--community-characters"></a>

## Explore / Community characters

- id: `explore--community-characters`
- Recording: [flows/explore--community-characters.mp4](flows/explore--community-characters.mp4) (4.2s)
- Part of: [Explore](#explore)

1. [Community top characters deck](screens.md#s0044) (`s0044`): Category opens the same swipe deck, filtered; UGC cards credit the creator (by @handle)

<a id="explore--category-deck"></a>

## Explore / Category deck

- id: `explore--category-deck`
- Recording: [flows/explore--category-deck.mp4](flows/explore--category-deck.mp4) (9.8s)
- Part of: [Explore](#explore)

1. [Trope deck: Enemies to lovers](screens.md#s0045) (`s0045`)

<a id="create"></a>

## Create

- id: `create`
- Recording: [flows/create.mp4](flows/create.mp4) (14.9s)

1. [Create: name](screens.md#s0046) (`s0046`): Character builder step 1: single vs multi-character, name
2. [Create: age and gender (350-gem cost)](screens.md#s0047) (`s0047`): Creating a custom character costs 350 gems, charged once at this step; VIP gets 2 free/month. With 111 gems the CTA becomes 'Get gems (350)'

<a id="profile"></a>

## Profile

- id: `profile`
- Recording: [flows/profile.mp4](flows/profile.mp4) (8s)
- Branches: [Settings](#profile--settings)

1. [Profile](screens.md#s0048) (`s0048`): User level, bio, invite shortcut, 'Your vibe' archetype radar (6 trait emojis) that forms from chat behaviour, 'Who you are' write-up. Shows the account's first name/bio

<a id="profile--settings"></a>

## Profile / Settings

- id: `profile--settings`
- Recording: none
- Part of: [Profile](#profile)

1. [Settings (preferences and support)](screens.md#s0049) (`s0049`): 15+ app languages incl. Arabic (Gulf), haptics toggle, feedback, legal, delete account. Upper section (account email, member since, free character credits: 0, restore purchases, theme) not shot: it shows the account email
