# Times table invaders

A Space Invaders style game for practising multiplication, made for a nine-year-old. Learning comes first; the aliens make it fun.

It is one HTML file with no build step and nothing to install.

## Play

Download or clone this repository and open `index.html` in a web browser.

Read the question at the bottom, then shoot the alien with the right answer. Only the front aliens, with white number signs, can be hit.

| Action | Keyboard | Touch or mouse |
|---|---|---|
| Move | Left and right arrows, or A and D | Tap or drag near the rocket |
| Shoot | Space or up arrow | Tap an alien |
| Answer a dive bomber | 1, 2 or 3 | Tap an answer |
| Hint | H | Give me a hint |
| Pause | P or Escape | Pause |

You have three shields. You lose one when slime or a dive bomber hits you, or when the aliens get too close. A wrong answer never costs a shield by itself.

## How it teaches

- **Choose the tables:** any mix from 2 to 12.
- **Hints teach a strategy:** for example, "10 × 7 is 70. Now halve it." for 5 × 7.
- **Dive bombers:** now and then an alien swoops down with its own question. Answer it or dodge it. A first miss gives a hint and another try.
- **Pit stops:** after a wave, up to three missed or dodged facts are practised with a dot picture, a number pad and no timer.
- **Extra practice:** missed facts come up more often.
- **Easing off:** if three of the last six first tries are wrong, the aliens slow down and stop attacking until three in a row are right.
- **My progress:** a grid shows which facts have been answered correctly three times in a row.

Scores and progress are saved only in the browser you play in.

## Change the speeds

In `index.html`, find `const PACE`. Each speed (`cruise`, `normal`, `turbo`) has these settings:

| Setting | What it does |
|---|---|
| `v` | How fast the aliens move sideways |
| `d` | How fast they come down |
| `bomb` | Average seconds between slime drops (`0` for none) |
| `dive` | Roughly how many seconds between dive bombers |
| `fall` | Seconds a dive bomber takes to swoop down before its final plunge |

Save the file and reload the page to see the change.

## How it is made

Plain HTML, CSS and JavaScript, with no libraries. The pictures are drawn with Canvas and the sounds are generated with Web Audio. The fonts, Lilita One and Nunito, load from Google Fonts; without an internet connection the game uses plainer lettering.
