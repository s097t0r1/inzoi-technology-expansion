# ZOnion — a fictional darknet browser

**Design concept for a later expansion.** The invitation, installation rules and seven activities below describe the intended player experience. The [first playable computer expansion](COMPUTER_EXPANSION.md) keeps its current scope. No release date, balance values or ModKit capabilities are assumed.

## Why a Zoi would use it

ZOnion gives a programmer a way to spend time in hacker culture outside work. A Zoi with a few minutes before dinner might browse an anonymous board. After a lonely day they might join an IRC conversation. With a free evening they could watch a demoscene production and try making their own.

The player can go straight to any activity. Watching a demo can inspire a creative session, but the game never requires it as a prerequisite. There is no sequence of jobs to finish.

## Invitation and installation

1. When a Zoi reaches **Programming level 3**, they immediately receive an in-game message from **Anonymous** introducing ZOnion. The invitation is guaranteed, with no random roll or waiting period.
2. The player can choose **Install ZOnion** on a computer when it suits the Zoi. The invitation leaves that choice to the player.
3. Once installation finishes, **Use ZOnion** opens a submenu on any computer that Zoi can normally use. Installation follows the Zoi across moves and computer replacements.
4. Each Zoi unlocks and installs ZOnion independently. A housemate using the same computer gets access only through their own progression and installation.

**Proposed safeguards for review.** Send the invitation once per Zoi. If the mod is added to an existing save, offer the same invitation to an eligible Zoi already at level 3 or above. Keep installation available if the player ignores or deletes the message. An interrupted installation should leave the option to try again.

## Computer menu

Choose **Use ZOnion**, select one activity and let the Zoi spend time on it alongside ordinary routines. The seven choices are part of the concept. The last column lists effects to playtest if the game supports them.

| Activity | What the Zoi does | Possible effect |
|---|---|---|
| Chat on IRC | Join a conversation in a fictional text channel | Social satisfaction and fun |
| Browse anonymous boards | Skim short posts, jokes and rumors | Fun and an occasional mood change |
| Read e-zines | Read a community publication about code and digital culture | Programming or critical thinking practice |
| Watch demoscene productions | Watch short audiovisual works made with code | Fun and inspiration |
| Create a demo | Compose a small audiovisual piece with code, graphics and music | Programming and creativity practice |
| Make ASCII art | Draw a picture with text characters | Creativity practice and fun |
| Listen to chiptune | Take a break with music inspired by vintage sound chips | Fun and inspiration |

Use ordinary computer actions and brief feedback. A demo here is an audiovisual work with no publishing or sales step. All channels, posts and media are fictional in-game content. The menu needs no simulated websites, live connections or real accounts.

## Boundaries and balance

- Keep native programming, publishing and freelance work available independently. ZOnion offers leisure, learning and creative expression. Its menu contains no contract board, faction conflict or competitive progression.
- **UMBRA access is deferred.** This design sets no invitation, prerequisite or unlock level for UMBRA.
- Preserve the Zoi's normal needs, schedule and ability to interrupt activities. Avoid paying for leisure or introducing a separate hacking skill.
- Compare reading and creating with ordinary programming practice. If one activity consistently gives the best skill gains and leisure benefits for the time spent, adjust its duration or effects. Check whether players can explain why they chose one activity over another.

## Feasibility and future checks

Reuse the [M00 evidence](../TECHNICAL_POC.md) and [capability register](../API_CAPABILITIES.md). These are follow-up questions for ZOnion. They introduce no new M00 gates.

| Open question | What to check in a disposable save |
|---|---|
| Can the game identify the correct Zoi, observe the skill threshold and deliver an immediate message? | Advance one of two Zois from level 2 to 3. Check the recipient, switch characters, reload and check for duplicate invitations. Test an existing level 4 Zoi separately. |
| Can installation follow a Zoi across computers and saves safely? | Install for one Zoi, switch users on the same computer, move home, replace the computer and reload. Verify that another save remains independent. |
| Can the computer menu support these actions and their outcomes? | Verify the install and use options, cancel during installation and during an activity, then retry. Check that feedback applies only to the acting Zoi and that ordinary computer actions still work. |

If the menu, messaging or per-Zoi persistence cannot be verified, revisit the affected rule before implementation. Timing, skill gains and mood effects remain open for playtesting.
