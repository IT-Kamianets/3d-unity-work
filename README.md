# 3d-unity-work

Hands-on tasks for a simulator game: a task is a list of steps at places, and the result is one number from 0 to 1. No scene objects, no engine references.

### Install

In Unity open Window > Package Manager > + > Add package from git URL and enter the URL with the version tag:

```text
https://github.com/IT-Kamianets/3d-unity-work.git#v<version>
```

or add it to `Packages/manifest.json` of the game (pin a tag, never a branch):

```json
{
  "dependencies": {
    "com.itkamianets.3d-unity-work": "https://github.com/IT-Kamianets/3d-unity-work.git#v0.3.0"
  }
}
```

The versions are listed on the [releases page](https://github.com/IT-Kamianets/3d-unity-work/releases) with their changelog. Unity needs 6000.7 or newer.

### Logic

- `WorkStep<TPlace>`: one step at a place of the game. Kinds: `Do` (press), `Timing` (start, stop in the good part), `Hold`, `Ask` (a question), `Change` (count money back), `Photo`, `Recipe` (put the right parts in) `Wait` (start it, it ends by itself), `Choose` (a question of taste, nothing is judged), `Watch` (goes on when the game says so) and `Enter` (the player enters things by id, for example on a till; all of `Wanted` and nothing else is right).
- `WorkTime(from, to, full, pace)`: how long the work takes in reality, in seconds, and how much faster the game shows it. `new WorkTime(25, 30, 40, 2.75)` is an espresso: good from 25 to 30 seconds, about 10 seconds of play.
- `WorkRun<TStep, TPlace>`: goes through the steps and judges them.
- `Skill` and `Help`: how many good tasks a player needs until nobody has to help.

### Status

Used by Coffee Shop Business Simulator.
