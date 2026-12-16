# Heyyyy: screens

49 screens in capture order. The written report is on [mobilebliss.io](https://www.mobilebliss.io/report/heyyyy), or see them by [flow](flows.md).

<a id="s0001"></a>

## 1. Splash (downloading update)

Wordmark + heart-eyes emoji; 18+ consent implied by continuing

- id: `s0001`
- Flow: [Onboarding](flows.md#onboarding)
- Patterns: Splash Screen, Loading
- Elements: Loading Indicator, Legal Text, Link

<img src="screens/s0001.webp" alt="Splash (downloading update)" width="280">

<a id="s0002"></a>

## 2. Welcome

Wordmark types itself out (hey -> heyyyy) while the emoji reacts; Google is the only sign-in option on Android

- id: `s0002`
- Flow: [Onboarding](flows.md#onboarding)
- Patterns: Welcome, Sign Up
- Elements: Animation, Social Sign-In Button, Legal Text, Link

<img src="screens/s0002.webp" alt="Welcome" width="280">

<a id="s0003"></a>

## 3. AI fiction disclaimer

'Before you fall in love…' — must acknowledge characters are fictional AI; shown over the swipe deck on first entry

- id: `s0003`
- Flow: [Onboarding](flows.md#onboarding)
- Patterns: Confirmation
- Elements: Dialog, Button, Legal Text, Link, Illustration

<img src="screens/s0003.webp" alt="AI fiction disclaimer" width="280">

<a id="s0004"></a>

## 4. Notification priming (welcome back)

Soft ask before the OS prompt: 'Turn on notifications so you never miss a match or new message'

- id: `s0004`
- Flow: [Onboarding](flows.md#onboarding)
- Patterns: Permission Priming
- Elements: Dialog, Button, Illustration

<img src="screens/s0004.webp" alt="Notification priming (welcome back)" width="280">

<a id="s0005"></a>

## 5. Notification permission

- id: `s0005`
- Flow: [Onboarding](flows.md#onboarding)
- Patterns: Permission Priming
- Elements: System Alert

<img src="screens/s0005.webp" alt="Notification permission" width="280">

<a id="s0006"></a>

## 6. Swipe deck

Tinder-style card: photo with story progress bars, name, trope chips, hook line, bio; Pass / Super Like / Like; gem balance chip in the header

- id: `s0006`
- Flow: [Swipe](flows.md#swipe)
- Patterns: Home, Browse & Discover
- Elements: Card, Chip, Icon Button, Tab Bar, Badge, Stat

<img src="screens/s0006.webp" alt="Swipe deck" width="280">

<a id="s0007"></a>

## 7. Swipe card (bio expanded)

Tapping the bio expands it over the photo; segment bar at top = photo gallery

- id: `s0007`
- Flow: [Swipe](flows.md#swipe)
- Patterns: Browse & Discover, Detail
- Elements: Card, Chip, Icon Button, Page Indicator

<img src="screens/s0007.webp" alt="Swipe card (bio expanded)" width="280">

<a id="s0008"></a>

## 8. Swipe card (photo 1 of 3)

Tap left/right half of the photo to step through the 3-photo gallery (Tinder pattern)

- id: `s0008`
- Flow: [Swipe](flows.md#swipe)
- Patterns: Browse & Discover
- Elements: Card, Page Indicator, Chip, Icon Button

<img src="screens/s0008.webp" alt="Swipe card (photo 1 of 3)" width="280">

<a id="s0009"></a>

## 9. Next card after pass

- id: `s0009`
- Flow: [Swipe / Passing a character](flows.md#swipe--passing-a-character)
- Patterns: Browse & Discover
- Elements: Card, Chip, Icon Button, Tab Bar

<img src="screens/s0009.webp" alt="Next card after pass" width="280">

<a id="s0010"></a>

## 10. Card after like

Right swipe: no instant match screen, card simply advances

- id: `s0010`
- Flow: [Swipe / Liking a character](flows.md#swipe--liking-a-character)
- Patterns: Browse & Discover
- Elements: Card, Chip, Icon Button, Tab Bar

<img src="screens/s0010.webp" alt="Card after like" width="280">

<a id="s0011"></a>

## 11. Super Like confirmation (70 gems)

Super Like = 70 gems for a guaranteed match; normal likes are free but not guaranteed

- id: `s0011`
- Flow: [Swipe / Super liking](flows.md#swipe--super-liking)
- Patterns: Confirmation, Pricing
- Elements: Dialog, Price Tag, Button

<img src="screens/s0011.webp" alt="Super Like confirmation (70 gems)" width="280">

<a id="s0012"></a>

## 12. Store

Gem hub: daily 5-gem claim, 5-day check-in boxes, invite reward, owned items (energy refill, date selfie), VIP upsell from $1.14/day

- id: `s0012`
- Flow: [Gem store](flows.md#gem-store)
- Patterns: Pricing, Promotion
- Elements: Navigation Bar, Button, Card, Stat, Badge, Price Tag, List

<img src="screens/s0012.webp" alt="Store" width="280">

<a id="s0013"></a>

## 13. Store (VIP plans)

VIP weekly $7.99 (was $17.99): +900 gems/wk, 30 daily gems vs 5, unlimited likes, 2x longer chats, unlimited sends (replies still capped per character). Monthly $19.99 (was $79.99): +4,000 gems/mo, 2 free custom characters/mo

- id: `s0013`
- Flow: [Gem store](flows.md#gem-store)
- Patterns: Paywall, Pricing
- Elements: Card, Price Tag, Badge, Button, List

<img src="screens/s0013.webp" alt="Store (VIP plans)" width="280">

<a id="s0014"></a>

## 14. Store (3-month and annual plans)

3-month $49.99 (was $249.99), annual $144.99 (was $966.49) 'Best option'; anchored 'per day' pricing

- id: `s0014`
- Flow: [Gem store](flows.md#gem-store)
- Patterns: Paywall, Pricing
- Elements: Card, Price Tag, Badge, Button, Legal Text

<img src="screens/s0014.webp" alt="Store (3-month and annual plans)" width="280">

<a id="s0015"></a>

## 15. Store (gem packs)

One-time offers (one per account): 5,000 gems $24.99 (was $99.99), 900 gems $7.99; regular: 400 gems $4.99, 1,000 gems $9.99

- id: `s0015`
- Flow: [Gem store](flows.md#gem-store)
- Patterns: Pricing, Promotion
- Elements: Card, Price Tag, Badge, Button, Section Header

<img src="screens/s0015.webp" alt="Store (gem packs)" width="280">

<a id="s0016"></a>

## 16. Store (gem packs, scrolled)

Full pack ladder: 400/$4.99, 1,000/$9.99, 2,500/$19.99, 6,500/$49.99, 12,000/$89.99, 28,000/$199.99 'Max savings'; every price shown with a struck-through anchor

- id: `s0016`
- Flow: [Gem store](flows.md#gem-store)
- Patterns: Pricing
- Elements: Grid, Card, Price Tag, Badge, Button

<img src="screens/s0016.webp" alt="Store (gem packs, scrolled)" width="280">

<a id="s0017"></a>

## 17. Daily gems claimed (cooldown)

Balance 103 -> 108; claim button becomes a 24h countdown

- id: `s0017`
- Flow: [Gem store / Claiming daily rewards](flows.md#gem-store--claiming-daily-rewards)
- Patterns: Success, Pricing
- Elements: Timer, Stat, Card

<img src="screens/s0017.webp" alt="Daily gems claimed (cooldown)" width="280">

<a id="s0018"></a>

## 18. Gift box (tap to open)

- id: `s0018`
- Flow: [Gem store / Claiming daily rewards](flows.md#gem-store--claiming-daily-rewards)
- Patterns: Achievement, Promotion
- Elements: Modal, Animation, Illustration

<img src="screens/s0018.webp" alt="Gift box (tap to open)" width="280">

<a id="s0019"></a>

## 19. Gift box (spinning)

Loot-box roulette: highlight cycles across 2/3/5 gems and an energy refill

- id: `s0019`
- Flow: [Gem store / Claiming daily rewards](flows.md#gem-store--claiming-daily-rewards)
- Patterns: Achievement
- Elements: Modal, Animation, Grid

<img src="screens/s0019.webp" alt="Gift box (spinning)" width="280">

<a id="s0020"></a>

## 20. Gift box reward (3 gems)

Day-1 small box: won 3 gems; 'Reclamar' (Claim) to collect

- id: `s0020`
- Flow: [Gem store / Claiming daily rewards](flows.md#gem-store--claiming-daily-rewards)
- Patterns: Achievement, Success
- Elements: Modal, Animation, Grid, Button

<img src="screens/s0020.webp" alt="Gift box reward (3 gems)" width="280">

<a id="s0021"></a>

## 21. Check-in streak (day 1 claimed)

Balance 108 -> 111; streak flame; Day 2 and 4 are mystery rewards revealed that day

- id: `s0021`
- Flow: [Gem store / Claiming daily rewards](flows.md#gem-store--claiming-daily-rewards)
- Patterns: Progress & Stats, Promotion
- Elements: Card, Badge, Timer, Progress Bar

<img src="screens/s0021.webp" alt="Check-in streak (day 1 claimed)" width="280">

<a id="s0022"></a>

## 22. Invite a friend

100 gems each; invitee must enter code within 48h and finish a first 'date' within 7 days. Shows the account's real invite code

- id: `s0022`
- Flow: [Gem store / Inviting a friend](flows.md#gem-store--inviting-a-friend)
- Patterns: Invite & Referral
- Elements: Navigation Bar, Button, List, Stat

<img src="screens/s0022.webp" alt="Invite a friend" width="280">

<a id="s0023"></a>

## 23. Matches list

Each match shows relationship level (Nv 2) and last-message time; sort by recent or 'available first' (characters can be resting)

- id: `s0023`
- Flow: [Matches](flows.md#matches)
- Patterns: Inbox & Notifications, Chat
- Elements: List, Avatar, Chip, Badge, Tab Bar, Segmented Control

<img src="screens/s0023.webp" alt="Matches list" width="280">

<a id="s0024"></a>

## 24. Chat (Bianca)

iMessage-like thread; level/XP bar under the header (Nivel 2, 50 XP); online dot; '+' action menu; existing history from this account

- id: `s0024`
- Flow: [Matches / Chatting with a character](flows.md#matches--chatting-with-a-character)
- Patterns: Chat
- Elements: Navigation Bar, Avatar, Progress Bar, Text Field, Icon Button, Badge

<img src="screens/s0024.webp" alt="Chat (Bianca)" width="280">

<a id="s0025"></a>

## 25. Chat action menu (gem prices)

Send image 15 gems; couple selfie 199 gems; ask for a date locked until relationship level 4

- id: `s0025`
- Flow: [Matches / Chatting with a character / Action menu](flows.md#matches--chatting-with-a-character--action-menu)
- Patterns: Chat, Pricing
- Elements: Menu, Price Tag, Icon, Badge

<img src="screens/s0025.webp" alt="Chat action menu (gem prices)" width="280">

<a id="s0026"></a>

## 26. Chat (composing)

- id: `s0026`
- Flow: [Matches / Chatting with a character](flows.md#matches--chatting-with-a-character)
- Patterns: Chat
- Elements: Text Field, Keyboard, Icon Button

<img src="screens/s0026.webp" alt="Chat (composing)" width="280">

<a id="s0027"></a>

## 27. Chat (typing indicator)

Character 'typing…' bubble; send button turns into a spinner

- id: `s0027`
- Flow: [Matches / Chatting with a character](flows.md#matches--chatting-with-a-character)
- Patterns: Chat, Loading
- Elements: Loading Indicator, Avatar, Text Field

<img src="screens/s0027.webp" alt="Chat (typing indicator)" width="280">

<a id="s0028"></a>

## 28. Chat (multi-message reply)

Character answers in several short bubbles, then proposes a plan; XP bar advances

- id: `s0028`
- Flow: [Matches / Chatting with a character](flows.md#matches--chatting-with-a-character)
- Patterns: Chat
- Elements: Avatar, Progress Bar, List

<img src="screens/s0028.webp" alt="Chat (multi-message reply)" width="280">

<a id="s0029"></a>

## 29. Date invitation card

'Bianca planned a date for you': narrated scene + Skip / Enter the date; chat input is locked until you enter

- id: `s0029`
- Flow: [Matches / Chatting with a character](flows.md#matches--chatting-with-a-character)
- Patterns: Chat, Promotion
- Elements: Card, Button, Illustration, Text Field

<img src="screens/s0029.webp" alt="Date invitation card" width="280">

<a id="s0030"></a>

## 30. Date scene 1 (narration)

Date = interactive story: title, 'Scene 1 of ~6' progress, narrated text, tap to continue

- id: `s0030`
- Flow: [Matches / Going on a date](flows.md#matches--going-on-a-date)
- Patterns: Session In Progress
- Elements: Progress Bar, Navigation Bar

<img src="screens/s0030.webp" alt="Date scene 1 (narration)" width="280">

<a id="s0031"></a>

## 31. Date choice

'What will you do?': 3 scripted replies (flirty / curious / witty) + free-text option

- id: `s0031`
- Flow: [Matches / Going on a date](flows.md#matches--going-on-a-date)
- Patterns: Session In Progress, Quiz & Assessment
- Elements: Selectable Option, Avatar, Progress Bar, Button

<img src="screens/s0031.webp" alt="Date choice" width="280">

<a id="s0032"></a>

## 32. Date generating ('shaping this moment…')

Generation loader copy: 'dando forma a este momento…'

- id: `s0032`
- Flow: [Matches / Going on a date](flows.md#matches--going-on-a-date)
- Patterns: Loading, Session In Progress
- Elements: Loading Indicator, Modal, Selectable Option

<img src="screens/s0032.webp" alt="Date generating ('shaping this moment…')" width="280">

<a id="s0033"></a>

## 33. Date free-text reply

Free-text answer inline under the suggested options; Cancel / Send

- id: `s0033`
- Flow: [Matches / Going on a date / Writing your own reply](flows.md#matches--going-on-a-date--writing-your-own-reply)
- Patterns: Session In Progress, Form
- Elements: Text Area, Keyboard, Button, Selectable Option

<img src="screens/s0033.webp" alt="Date free-text reply" width="280">

<a id="s0034"></a>

## 34. Date final scene

Scene 6 of 6: 'Finish the date and find out how it went'

- id: `s0034`
- Flow: [Matches / Going on a date](flows.md#matches--going-on-a-date)
- Patterns: Session In Progress
- Elements: Avatar, Button, Progress Bar

<img src="screens/s0034.webp" alt="Date final scene" width="280">

<a id="s0035"></a>

## 35. Date result

Outcome tier + compatibility 8/10 + in-character letter; XP +40 toward relationship level; upsell: free date selfie (normally 199 gems in chat). Letter addresses the account's first name

- id: `s0035`
- Flow: [Matches / Going on a date / Date result](flows.md#matches--going-on-a-date--date-result)
- Patterns: Session Complete, Progress & Stats
- Elements: Modal, Stat, Button, Illustration

<img src="screens/s0035.webp" alt="Date result" width="280">

<a id="s0036"></a>

## 36. Date selfie (choose your photo)

Date selfie composites the user's own photo with the character; needs a gallery upload

- id: `s0036`
- Flow: [Matches / Going on a date / Taking a date selfie](flows.md#matches--going-on-a-date--taking-a-date-selfie)
- Patterns: Create & Edit
- Elements: Dialog, Button

<img src="screens/s0036.webp" alt="Date selfie (choose your photo)" width="280">

<a id="s0037"></a>

## 37. Chat after date (recap + paid voice note)

Date recap card in thread (Success, +40 XP, 8/10); then a voice message gated at 50 gems with a free 'view transcript'; floating heart button bottom-left

- id: `s0037`
- Flow: [Matches / Chatting with a character](flows.md#matches--chatting-with-a-character)
- Patterns: Chat, Pricing
- Elements: Card, Badge, Chip, Price Tag, Progress Bar, Floating Action Button

<img src="screens/s0037.webp" alt="Chat after date (recap + paid voice note)" width="280">

<a id="s0038"></a>

## 38. Voice note transcript (free)

Transcript is free; hearing the voice costs 50 gems

- id: `s0038`
- Flow: [Matches / Chatting with a character / Unlocking a voice note](flows.md#matches--chatting-with-a-character--unlocking-a-voice-note)
- Patterns: Chat
- Elements: Playback Controls, Price Tag, Card, Link

<img src="screens/s0038.webp" alt="Voice note transcript (free)" width="280">

<a id="s0039"></a>

## 39. Character profile

Big photo, online state, level/XP, trope chips, hook + bio, 'Shared moments' memory log of past dates

- id: `s0039`
- Flow: [Matches / Character profile](flows.md#matches--character-profile)
- Patterns: Profile, Detail
- Elements: Hero Image, Chip, Progress Bar, Section Header, Link

<img src="screens/s0039.webp" alt="Character profile" width="280">

<a id="s0040"></a>

## 40. Character profile (scrolled)

Shared-moments memory, photo album (date photos), per-character 'Always narrate' toggle

- id: `s0040`
- Flow: [Matches / Character profile](flows.md#matches--character-profile)
- Patterns: Profile, Settings
- Elements: Section Header, Grid, Switch, Card

<img src="screens/s0040.webp" alt="Character profile (scrolled)" width="280">

<a id="s0041"></a>

## 41. Explore: Tropes

Romance-trope taxonomy as image tiles: slow burn, enemies to lovers, sunshine, lone wolf, protective, dark intensity, mystery, chaotic, flirty, romance

- id: `s0041`
- Flow: [Explore](flows.md#explore)
- Patterns: Browse & Discover, Category
- Elements: Segmented Control, Grid, Card, Tab Bar

<img src="screens/s0041.webp" alt="Explore: Tropes" width="280">

<a id="s0042"></a>

## 42. Explore: Genres

- id: `s0042`
- Flow: [Explore](flows.md#explore)
- Patterns: Browse & Discover, Category
- Elements: Segmented Control, Grid, Card

<img src="screens/s0042.webp" alt="Explore: Genres" width="280">

<a id="s0043"></a>

## 43. Explore: Community

UGC: your characters, most popular community characters, + create new

- id: `s0043`
- Flow: [Explore](flows.md#explore)
- Patterns: Browse & Discover
- Elements: Segmented Control, Grid, Card

<img src="screens/s0043.webp" alt="Explore: Community" width="280">

<a id="s0044"></a>

## 44. Community top characters deck

Category opens the same swipe deck, filtered; UGC cards credit the creator (by @handle)

- id: `s0044`
- Flow: [Explore / Community characters](flows.md#explore--community-characters)
- Patterns: Browse & Discover, Category
- Elements: Card, Chip, Icon Button, Navigation Bar

<img src="screens/s0044.webp" alt="Community top characters deck" width="280">

<a id="s0045"></a>

## 45. Trope deck: Enemies to lovers

- id: `s0045`
- Flow: [Explore / Category deck](flows.md#explore--category-deck)
- Patterns: Browse & Discover, Category
- Elements: Card, Chip, Icon Button, Navigation Bar

<img src="screens/s0045.webp" alt="Trope deck: Enemies to lovers" width="280">

<a id="s0046"></a>

## 46. Create: name

Character builder step 1: single vs multi-character, name

- id: `s0046`
- Flow: [Create](flows.md#create)
- Patterns: Create & Edit, Form
- Elements: Segmented Control, Text Field, Keyboard, Button

<img src="screens/s0046.webp" alt="Create: name" width="280">

<a id="s0047"></a>

## 47. Create: age and gender (350-gem cost)

Creating a custom character costs 350 gems, charged once at this step; VIP gets 2 free/month. With 111 gems the CTA becomes 'Get gems (350)'

- id: `s0047`
- Flow: [Create](flows.md#create)
- Patterns: Create & Edit, Form, Pricing
- Elements: Text Field, Selectable Option, Button, Price Tag

<img src="screens/s0047.webp" alt="Create: age and gender (350-gem cost)" width="280">

<a id="s0048"></a>

## 48. Profile

User level, bio, invite shortcut, 'Your vibe' archetype radar (6 trait emojis) that forms from chat behaviour, 'Who you are' write-up. Shows the account's first name/bio

- id: `s0048`
- Flow: [Profile](flows.md#profile)
- Patterns: Profile, Progress & Stats
- Elements: Avatar, Chart, Button, Badge, Tab Bar

<img src="screens/s0048.webp" alt="Profile" width="280">

<a id="s0049"></a>

## 49. Settings (preferences and support)

15+ app languages incl. Arabic (Gulf), haptics toggle, feedback, legal, delete account. Upper section (account email, member since, free character credits: 0, restore purchases, theme) not shot: it shows the account email

- id: `s0049`
- Flow: [Profile / Settings](flows.md#profile--settings)
- Patterns: Settings, Language & Region, Help & Support
- Elements: Radio Button, Switch, List, Section Header, Button

<img src="screens/s0049.webp" alt="Settings (preferences and support)" width="280">
