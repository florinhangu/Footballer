<div align="center">

# Footballer

### A tale beyond the pitch.

**A single-player football career game about becoming a professional, earning your place and building a life beyond the pitch.**

**Unity 6 · Android first · Offline career · Tap & swipe · English (UK) / Romanian**

[Your career](#your-career-starts-here) · [Match day](#step-onto-the-pitch) · [The football world](#a-world-that-keeps-playing) · [Preview gallery](docs/PREVIEWS.md) · [Editor](docs/FOOTBALLER-EDITOR.md) · [Development](#development-status)

</div>

Footballer puts you in the boots of **one footballer**, not the manager of a club. Start
at 15, with no club, take your chances at youth trials, earn a contract and
decide how you want to grow as a player. Your performances, decisions, finances,
fitness and relationships with the football world shape the career you build.

The current game is being rebuilt in **Unity** for Android, preserving its
original football database and Authority Match Engine (ME) while redesigning
the interface and interactive systems.

<div align="center">
  <a href="media/unity/previews/match-2d.png"><img src="media/unity/previews/match-2d.png" width="43%" alt="Live match view"></a>
  <a href="media/unity/previews/training-2d.png"><img src="media/unity/previews/training-2d.png" width="43%" alt="Passing accuracy drill"></a>
</div>
<p align="center"><em>2D match and training development previews. Each image opens separately at its original resolution. These are approved interface previews, not APK screenshots; displayed values are illustrative.</em></p>

## Your career starts here

Create your player, choose a natural position, preferred foot, physical profile,
nationality and, optionally, a second citizenship. Your first three trial
invitations arrive over the opening weeks. Perform on the pitch, weigh up real
club offers and negotiate your first contract.

- Begin as a **Youth prospect**. Consistent U19 performances can earn a promotion
  to the senior squad; a young player does not automatically become a starter.
- Develop technical, tactical, physical and goalkeeping attributes appropriate to
  your position. Match ratings, training and the coach's decisions shape your role.
- Request your shirt number, request a transfer or loan, negotiate contracts and
  manage your relationship with your club.
- International calls can come from either nationality. Youth representation does
  not lock the senior national team; the accepted senior selection does.
- Follow club and country appearances, career history, personal records,
  honours, injuries, recovery and retirement decisions in a locally saved career.

<div align="center">
  <a href="media/unity/previews/career-home.png"><img src="media/unity/previews/career-home.png" width="43%" alt="Career dashboard and recent form"></a>
  <a href="media/unity/previews/player-profile.png"><img src="media/unity/previews/player-profile.png" width="43%" alt="Player profile"></a>
</div>
<p align="center"><em>Development previews: career dashboard and player profile.</em></p>

## Step onto the pitch

The current Unity edition uses an interactive **2D match engine**, not a
pre-rendered sequence or a randomly assigned score. The original Authority ME
rules are carried into C#, and the match produces the results and performances
that feed the career.

Play with a compact scoreboard, match clock, ground, attendance and weather
information above the pitch, and live commentary underneath it. Control the
ball with taps and swipes; watch team-mates and opponents adapt to the situation
as you play.

- Passing, shooting, crossing, movement, pressing, covering and goalkeeping.
- Set pieces, legal restarts, offsides, fouls, cards, substitutions and injuries.
- Two-team walk-ins, referee, half-time and full-time presentations, goal nets,
  ball movement and match statistics.
- **Four minutes per half at 1×** of active play, with a saved match-speed slider
  from **1× to 3×** in 0.25× increments. Stoppages still stop the match clock.
- **800 contextual commentary entries in each language**: 600 match moments and
  200 historical/contextual lines, chosen according to the actual event, stage,
  competition and teams involved.

### 3D motion research

Original modular male and female footballer models are in development. The
character pipeline includes Unity Humanoid rigs, fitted football kits with
interchangeable colour patterns, modular hair and facial controls, and a 3D
training environment for testing movement.

[Running locomotion - R4 comparison](media/unity/previews/locomotion-r4-comparison.mp4) · [Idle and turning - R4 preview](media/unity/previews/idle-turn-r4-preview.mp4)

*Original, silent Blender development renders of character movement, not captures
of an installed APK or the 3D match engine.*

## Earn your place

Train in **20 interactive 2D football drills**, with a separate recovery option.
Practise control, passing, shooting, crossing, movement, defending, aerial play
and set pieces. Weekly sessions, club training facilities and your performance
determine development. Training results and equipment effects carry into your
career.

Your starting boots are permanent. Later pairs come in 25 colour palettes,
with differing durability, bonuses and penalties. Equip and manage your
purchases through the inventory.

<div align="center">
  <a href="media/unity/previews/training-2d.png"><img src="media/unity/previews/training-2d.png" width="43%" alt="Passing accuracy drill"></a>
  <a href="media/unity/previews/training-result.png"><img src="media/unity/previews/training-result.png" width="43%" alt="Training result and attribute gains"></a>
</div>
<p align="center"><em>Development previews: interactive passing drill and the post-training result.</em></p>

## A world that keeps playing

Football continues beyond the team you represent. Domestic seasons, cups,
promotion, relegation, play-offs, international club competitions and national
teams all have their own schedules and progression. The game uses a 60-week
career year from July to June.

| Football database and content | Current catalogue |
| :--- | ---: |
| Playable countries | **151** |
| Nationality entries | **213** |
| Clubs | **8,822** |
| Domestic leagues in the world-season verification | **403** |
| International competition definitions | **24** |
| Trophy catalogue illustrations | **583** |
| Updated club ratings | **6,173** |
| Training-facility entries completed (distinct clubs) | **3,430 (3,413)** |
| Original story variants per language (including trials) | **1,632** |
| Contextual story backgrounds | **34** |

The original club identities and competition data remain the foundation.
Domestic league formats have been reviewed against football regulations, with
adaptations where the existing club catalogue requires them. The 24
international competition definitions retain the original game structure.
Club ratings and senior training facilities have been reviewed and updated.
Where a value could not be verified, the game's existing calibrated data has
been retained. Footballer is an independent football career game.

<div align="center">
  <a href="media/unity/previews/career-calendar.png"><img src="media/unity/previews/career-calendar.png" width="43%" alt="Competition-coloured fixture calendar"></a>
  <a href="media/unity/previews/team-overview.png"><img src="media/unity/previews/team-overview.png" width="43%" alt="Team overview and coach"></a>
</div>
<p align="center"><em>Development previews: the fixture calendar and team/coach overview. Kit branding and rating details have since been refined.</em></p>

## Moments that make a career

The story system follows your progress through your first trials and contract,
debut, first-team promotion, national-team selection, fan interactions, captaincy,
transfers, individual honours, cup finals and trophies. The story is linked to
actual career events, rather than a fixed scripted path.

There are **66 opening-trial variants** and **1,566 further career variants** in
each of the two languages. The illustrations are selected to match the event
and the context of each scene.

<div align="center">
  <a href="media/unity/SeniorTraining.jpg"><img src="media/unity/SeniorTraining.jpg" width="23%" alt="Original story illustration: a youth player approaching senior first-team training"></a>
  <a href="media/unity/Armband.jpg"><img src="media/unity/Armband.jpg" width="23%" alt="Original story illustration: the captain's armband in a dressing room"></a>
  <a href="media/unity/NationalLineup.jpg"><img src="media/unity/NationalLineup.jpg" width="23%" alt="Original story illustration: national-team players lined up for the anthem"></a>
</div>

<p align="center"><em>Selected story backgrounds included in the Unity game — illustrations, not match-renderer screenshots. Select an image to view it at full resolution.</em></p>

<div align="center">
  <a href="media/unity/MatchAction.jpg"><img src="media/unity/MatchAction.jpg" width="30%" alt="Original story illustration of a competitive football match"></a>
  <a href="media/unity/FanPhoto.jpg"><img src="media/unity/FanPhoto.jpg" width="30%" alt="Original story illustration of a footballer taking a photo with supporters"></a>
</div>

## Life away from the pitch

Manage your finances in **Varan**, the fictional in-game currency, and balance
your career with life outside football. Training, recovery, housing, transport,
shopping and leisure all have their place in a weekly routine.

The in-game phone includes messages, an agent, club directory, the football
world, trophies, property and vehicle markets, and travel. City activities
include eight playable minigames with NPC opponents: billiards, bowling,
darts, tennis, air hockey, chess, backgammon and Texas Hold'em. The minigames
are fictional in-game leisure activities, not real-money gambling.

<div align="center">
  <a href="media/unity/previews/phone.png"><img src="media/unity/previews/phone.png" width="43%" alt="In-game phone apps"></a>
  <a href="media/unity/previews/city.png"><img src="media/unity/previews/city.png" width="43%" alt="City and leisure categories"></a>
</div>
<p align="center"><em>Development previews: in-game phone and city hub.</em></p>

<div align="center">
  <a href="media/unity/previews/billiards.png"><img src="media/unity/previews/billiards.png" width="43%" alt="Billiards"></a>
  <a href="media/unity/previews/darts.png"><img src="media/unity/previews/darts.png" width="43%" alt="Darts"></a>
</div>
<p align="center"><em>Development previews: two of the eight interactive city minigames.</em></p>

[Explore all eight minigame previews and additional match screens](docs/PREVIEWS.md).

## Your club's identity

Club and national-team colours are used to generate recognisable home, away
and alternative kits. The branding system combines the game's original crest
designs, technical manufacturer marks and a large fictional sponsor catalogue.

- **18 shared manufacturer marks** and additional locally generated suppliers.
- **9,367 possible fictional sponsor identities** across domestic, continental
  and worldwide markets, using 50 reusable font faces.
- Sponsor eligibility follows league level, club overall, country and previous
  league performance; multi-season contracts persist until they expire.
- U19 sides inherit the senior club's equipment and sponsor identity. Kit
  editions follow the club's league and renewal cycle.

<div align="center">
  <a href="media/unity/kit-artwork.png"><img src="media/unity/kit-artwork.png" width="42%" alt="Approved yellow kit design reference with a small technical mark, crest and outlined HORIZON sponsor"></a>
</div>

<p align="center"><em>Kit artwork reference showing the approved branding proportions and fabric finish; not a runtime screen capture.</em></p>

## Development status

**The Unity edition is in active Android development and private testing.** The
presented football, training, career, economic, story and city systems are the
current implementation; source-level regression tests have been run. Private Android builds have been tested on physical devices. The current build is undergoing further validation. A public APK has not been released from this presentation
repository.

The current private Android build (3.1.163, version code 21) has been installed
on a physical Android device; gameplay validation for this build is pending.

The 2D edition includes match audio and a separate **Footballer Editor**.
The standalone Windows editor is in private testing; a Linux distribution and
public downloads are planned after validation. The editor supports club profiles,
2D equipment artwork, competition regulations (including multi-stage league
formats), and data-pack exports. 3D training and character-animation prototypes
are under active development; full 3D match gameplay remains future work. The
interface and motion previews are development examples, not evidence of device
performance. Official APK screenshots will be added after device testing.

[Footballer Editor](docs/FOOTBALLER-EDITOR.md) · [Downloads and status](https://github.com/florinhangu/Footballer/releases) · [Credits](docs/CREDITS.md) · [Audio recording credits](docs/AUDIO-CREDITS.md)

<div align="center">

**Created and directed by Florin Hangu.**

Built with [Unity](https://unity.com/) and development assistance from
[ChatGPT](https://chatgpt.com/) and [Codex](https://openai.com/codex/).

<img src="media/branding/chatgpt.webp" width="40" alt="ChatGPT logo">

</div>
