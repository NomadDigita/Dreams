# Dreams

**Asiwaju Collections** · 27 interactive products · Design and engineering plan

Imagine a student pulling five years of their life from a receipt printer. A remote worker turns a globe and finally sees why converting a salary and matching its buying power give different numbers. Both should be able to check the result, change an assumption and walk away with something useful.

## Our mission

Build small, ambitious experiences that make difficult everyday questions easy to explore. Start with people using ordinary phones, limited data and a few spare minutes. Let them try the useful part before asking for an account. Protect the details they would never want to share.

## Our vision

Create a collection of independently useful tools with the curiosity of a science museum and the care of a well-made instrument. A visitor should remember what their hands did and understand what the result means. An idea born in Nigeria should feel at home in Lagos and travel well across languages, currencies and devices.

## Start here

1. **[LifeReceipt](projects/02-lifereceipt/README.md)** — first build. Prove the time arithmetic, then the motor, tear and private export.
2. **[SameMoney](projects/01-samemoney/README.md)** — second build. Validate the source pipeline and calculations before connecting them to the globe.
3. **[Engineering field guide](docs/engineering.md)** — architecture, interaction protocol, performance budgets, privacy and release evidence.
4. **[First implementation milestones](docs/first-builds.md)** — ordered changes and observable exit tests.
5. **[Original handbook](archive/Asiwaju-Handbook.html)** — download and open locally for the searchable first edition. The project folders extend that edition and take precedence for future work.

## How we work

Every project below has its own technical brief. Catalogue numbers preserve the original idea list. Only the first two build priorities are committed. Remaining concepts need discovery before scheduling. This repository currently documents intent. No runtime or deployment is included.

**Review the result before the spectacle.** A beautiful scene with a wrong answer fails. A correct scene that only works with a mouse also fails. The first development PR should demonstrate one complete interaction, its alternative controls and a deliberate failure test.

## Project directory

### 01 · [SameMoney](projects/01-samemoney/README.md)

**How far would the same pay go abroad?** Drag the globe, tap an economy and pin it. Keep the home anchor fixed while dragging the salary dial. Converted amounts move, relative colour stays stable. A time scrubber switches complete yearly snapshots.

**Engineering focus** — Globe and comparison engine. [Specification and acceptance tests](projects/01-samemoney/README.md)

### 02 · [LifeReceipt](projects/02-lifereceipt/README.md)

**Where did the last five years go?** Press Print to feel a motor catch, watch the paper advance, then pull the free edge sideways to tear. A second gesture folds the receipt beside a proposed routine. Keep tap controls for every gesture.

**Engineering focus** — Paper, motor and time accounting. [Specification and acceptance tests](projects/02-lifereceipt/README.md)

### 03 · [BeforeHere](projects/03-beforehere/README.md)

**What stood here before this street existed?** Drag a lens over a present-day street to uncover an archived scene. Snap to dated landmarks to explain what changed.

**Engineering focus** — Time window. [Specification and acceptance tests](projects/03-beforehere/README.md)

### 04 · [WorthTheTrip](projects/04-worththetrip/README.md)

**How much pay survives the commute?** Race two day clocks from waking to returning home. Move an office-days slider to see the point where the offers trade places.

**Engineering focus** — Two journeys. [Specification and acceptance tests](projects/04-worththetrip/README.md)

### 05 · [ForgottenYou](projects/05-forgottenyou/README.md)

**Which childhood sounds do you still recognise?** Turn a radio dial through a childhood decade. Play a short licensed clue, lock a guess, then open the context behind the sound.

**Engineering focus** — Memory radio. [Specification and acceptance tests](projects/05-forgottenyou/README.md)

### 06 · [Internet Graveyard](projects/06-internet-graveyard/README.md)

**Where did your favourite websites go?** Walk a miniature timeline of services. Hover or focus a marker to reconstruct its final interface, then follow where its users went.

**Engineering focus** — Archive walk. [Specification and acceptance tests](projects/06-internet-graveyard/README.md)

### 07 · [Inflation Machine](projects/07-inflation-machine/README.md)

**What could this amount buy when you were a child?** Scrub years and watch identical packs leave the basket one by one. Tap a pack to inspect its price evidence and change left over.

**Engineering focus** — Living basket. [Specification and acceptance tests](projects/07-inflation-machine/README.md)

### 08 · [Screenshot Rescue](projects/08-screenshot-rescue/README.md)

**What did you forget to blur?** Sweep a magnifier across a screenshot, accept or reject each finding and inspect the flattened output at pixel scale.

**Engineering focus** — Redaction workbench. [Specification and acceptance tests](projects/08-screenshot-rescue/README.md)

### 09 · [BornElsewhere](projects/09-bornelsewhere/README.md)

**What conditions surrounded your birth year elsewhere?** Spin a physical-looking globe, then peel back a yearbook for the selected economy. A second panel explains the odds.

**Engineering focus** — Birth draw. [Specification and acceptance tests](projects/09-bornelsewhere/README.md)

### 10 · [Subscription Funeral](projects/10-subscription-funeral/README.md)

**What do your recurring payments add up to?** Slide forward through a calendar while subscriptions land as coins on their due dates. Mute a service and see which future charges disappear.

**Engineering focus** — Renewal waterfall. [Specification and acceptance tests](projects/10-subscription-funeral/README.md)

### 11 · [WhereIsMyName](projects/11-whereismyname/README.md)

**Where else does your name appear?** Turn a dial from absolute counts to prevalence. Watch region shading change and tap a variant to hear a permitted pronunciation.

**Engineering focus** — Name atlas. [Specification and acceptance tests](projects/11-whereismyname/README.md)

### 12 · [LastTime](projects/12-lasttime/README.md)

**How many visits fit into the years you choose?** Move a visits-per-year slider and see the next few years fill with small lights. Pick a light to suggest an actual date.

**Engineering focus** — Visit constellation. [Specification and acceptance tests](projects/12-lasttime/README.md)

### 13 · [PricePerHour](projects/13-priceperhour/README.md)

**How many hours of work does this cost?** Turn a price dial and watch a workday clock fill, then stack full shifts beside the remaining hours.

**Engineering focus** — Work clock. [Specification and acceptance tests](projects/13-priceperhour/README.md)

### 14 · [RentRadar](projects/14-rentradar/README.md)

**What could your rent get you in another city?** Slide a rent budget across cities and compare floor areas as rooms drawn at the same scale. Toggle the cash needed on move-in day.

**Engineering focus** — Rent floor plan. [Specification and acceptance tests](projects/14-rentradar/README.md)

### 15 · [FreeTwin](projects/15-freetwin/README.md)

**Which free tool can do this exact job?** Drop a screenshot into a local matcher, confirm the app and lock the three features you refuse to lose. See alternatives rearrange as locks change.

**Engineering focus** — Feature switchboard. [Specification and acceptance tests](projects/15-freetwin/README.md)

### 16 · [DeletedTomorrow](projects/16-deletedtomorrow/README.md)

**What would you say if the board emptied tonight?** Watch a shared wall assemble in real time. At the UTC boundary every tile falls away and the next room opens.

**Engineering focus** — Midnight wall. [Specification and acceptance tests](projects/16-deletedtomorrow/README.md)

### 17 · [PassportLottery](projects/17-passportlottery/README.md)

**How different could a journey be with another passport?** Draw an issuing country and animate accessible routes on a map. Select a route to reveal every assumption and the official evidence.

**Engineering focus** — Route wheel. [Specification and acceptance tests](projects/17-passportlottery/README.md)

### 18 · [OnePhotoEarth](projects/18-onephotoearth/README.md)

**What did the world look like today?** Zoom from a globe of today’s photographs to a single credited image. Replay the day in capture or submission order with clear labels.

**Engineering focus** — Daily mosaic. [Specification and acceptance tests](projects/18-onephotoearth/README.md)

### 19 · [FutureBill](projects/19-futurebill/README.md)

**What will this purchase cost to own?** Scrub a product’s lifetime and see the moment a cheaper purchase becomes the costlier one. Tap any jump for its underlying bill.

**Engineering focus** — Ownership simulator. [Specification and acceptance tests](projects/19-futurebill/README.md)

### 20 · [TimeExchange](projects/20-timeexchange/README.md)

**Can one hour of your skill buy one hour of someone else’s?** Overlay two weekly calendars and snap two exchange sessions into common free space. Show why each proposed partner fits.

**Engineering focus** — Skill matching room. [Specification and acceptance tests](projects/20-timeexchange/README.md)

### 21 · [EmergencyCard](projects/21-emergencycard/README.md)

**Can someone find your chosen emergency contact offline?** Flip between the front and reverse of a life-size card, then preview a print sheet with trim marks. Check readability at large text sizes.

**Engineering focus** — Pocket card press. [Specification and acceptance tests](projects/21-emergencycard/README.md)

### 22 · [WhatChanged](projects/22-whatchanged/README.md)

**What changed between these two versions?** Drag a synchronized lens over two files, blink between versions or step through changes by keyboard. Toggle noise filtering with the hidden count visible.

**Engineering focus** — Difference microscope. [Specification and acceptance tests](projects/22-whatchanged/README.md)

### 23 · [VoiceWill](projects/23-voicewill/README.md)

**Can a voice note arrive on a future birthday?** Record a voice note, inspect the waveform and rehearse the recipient experience before sealing it for a chosen date.

**Engineering focus** — Future listening room. [Specification and acceptance tests](projects/23-voicewill/README.md)

### 24 · [DigitalFootprint](projects/24-digitalfootprint/README.md)

**What can strangers see on your public profiles?** Toggle between your own checklist and a visitor’s view. Remove a field from the simulation and see what still needs verification.

**Engineering focus** — Privacy mirror. [Specification and acceptance tests](projects/24-digitalfootprint/README.md)

### 25 · [EarthBirthday](projects/25-earthbirthday/README.md)

**What happened on the day you were born?** Turn the date wheels and see an edition assemble from dated stories, maps and permitted images. Tap any headline for provenance.

**Engineering focus** — Date press. [Specification and acceptance tests](projects/25-earthbirthday/README.md)

### 26 · [QueueCheck](projects/26-queuecheck/README.md)

**How long have people actually waited here today?** Start a private timer, then see a venue timeline pulse as independently reported waits arrive or expire. Let users inspect how many reports support the estimate.

**Engineering focus** — Queue pulse. [Specification and acceptance tests](projects/26-queuecheck/README.md)

### 27 · [OneDollarEarth](projects/27-onedollarearth/README.md)

**What can one US dollar buy on your street?** Rotate a globe of photographed purchases. Line up the same item in three cities and switch between what was actually bought and equivalent quantities.

**Engineering focus** — Dollar market. [Specification and acceptance tests](projects/27-onedollarearth/README.md)
