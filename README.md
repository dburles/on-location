# On Location

See every screen of your app, in every situation, without the work of getting there.

Error messages, empty lists, expired codes and step 4 of signing up are slow to reach, so they rarely get looked at, and faults in them go unnoticed. On Location gives each one its own address. It runs your real app with a made-up server, goes to that screen, and says why it looks the way it does.

People can look through them all in minutes. Agents can open, read and check them by themselves. It's for development only, and is never part of what you publish.

This isn't a package. It's a seed: one [spec](SPEC.md) that a coding agent reads, and then builds the right version for your project. How it's built follows your app. How it looks and how you use it are the same everywhere.

The name is from film: shooting on location means in the real place, not on a set. Your screens are shown in the real app, not on a set built for them.

## What you get

- **A list** of your screens in each situation, with the chosen one beside it, for looking through them quickly.
- **The reason for each**: who the person is, what data exists and what just happened.
- **An address for each**, with a clear "ready" or "failed", so agents can open, read and check screens by themselves. Checking all of them takes one call.
- **Tests** that notice a page missing from the list, and keep the tool out of what you publish.
- **A guide** in your project, so that later agents know how to use it and when to update it.

## How it works

Your real app runs, with its own routing, data loading and error handling. Only the world outside it is made up: server replies, sign-in and storage. Then On Location presses the real buttons and types in the real fields to get to the screen.

Each situation is described like this:

```js
{
  group: "Signing in",
  screen: "Enter your code",
  when: "Wrong code",
  because: "They typed a code that isn't the one we sent. The made-up server treats 000000 as wrong.",
  path: "/",
  world: { signedIn: false },
  steps: [
    { type: "robin@example.com", into: "Email address" },
    { press: "Email me a code" },
    { type: "000000", into: "Code" },
    { press: "Continue" },
  ],
}
```

Its group, screen and situation make its address, which always opens the same screen:

```text
?show=signing-in/enter-your-code/wrong-code
```

## What it suits

Web apps whose screens change with data, sign-in, errors or steps, whatever they're built with. The idea should carry over to phone and desktop apps, but that hasn't been tried.

It can't show whether your real server answers the way the made-up one does, so keep testing the two together. Some things can't be made up, such as video calls.

**On Location is still being tested, and the spec is evolving.** It stays at version 0.1.0 until it settles, so use the newest copy.

## Use it

Ask your agent, from inside your project:

```text
Download https://raw.githubusercontent.com/dburles/on-location/main/SPEC.md, read all of it rather than a summary, and follow it on this project.
```

It first decides whether this would help your project. If not, it says why and stops. If so, it proposes a plan for you to agree to.

## Update it

The spec improves over time, and a project can take in what's new without starting again. Ask your agent:

```text
Download https://raw.githubusercontent.com/dburles/on-location/main/SPEC.md, read all of it rather than a summary, and update this project's On Location to the newest version.
```

It reads what has changed since your version, and proposes what suits your project. It leaves your own choices alone, and your situations too unless a change needs them to be different.

## How is this different from Storybook?

Storybook is for building and documenting components. On Location is for seeing the screens of your real app, as people get them.

- **Your app does the work.** Routing, sign-in and data loading are your app's own, so there's nothing to recreate. You make up the outside world once, and each situation only says what's different.
- **It's shaped around your project.** Your agent writes it for your app, following the framework and structure you already have.
- **It's made for agents as well as people.** Each screen says when it's ready, whether it can be trusted and why it looks the way it does, so an agent can review them all by itself.

## Add-ons

Add-ons are seeds of their own, for things that not every project needs. Each one builds on On Location, so set that up first.

### Compare

Change a button on one screen, and you may have changed it on ten others. [Compare](COMPARE.md) finds out. It's for visual regression testing, built on the screens that On Location can already open.

When a change is finished:

1. **Your agent says what should change**, before it looks: which screens, and how.
2. **Code compares every screen**, before the change and after it, at phone and computer sizes, in light and dark. It's exact, so it catches what eyes miss.
3. **A fresh agent judges what differs.** It didn't make the change, so it sees what's there and not what was meant.
4. **You get only what needs a decision**, and often that's nothing.

For example, you ask for a solid red Delete button in the box that asks "Are you sure?". The box changes, as predicted. So does the button on the page behind it, because the two share a style. Nobody predicted that, so you get one question: did you want both?

Visual regression tests are often tiresome, with saved pictures to keep up to date and piles of differences to approve. Compare is different:

- **It knows what you meant.** Differences are held up against the prediction, so the ones you wanted don't need approving one by one. A screen that should have changed and didn't is caught too.
- **It knows what each screen is for.** On Location records why each one looks the way it does, so a difference can be judged and not only spotted.
- **It groups by cause.** If one edit alters forty screens, that's one thing to look at.
- **There are no pictures to look after.** Before and after are both made fresh each time, then thrown away.
- **It covers what's hard to reach**, such as errors, empty lists and the last step of a form, as On Location already goes there.

It only says what changed, and not whether a screen was right to begin with. It can't see a screen that isn't in On Location.

To add it, ask your agent:

```text
Download https://raw.githubusercontent.com/dburles/on-location/main/COMPARE.md, read all of it rather than a summary, and follow it on this project.
```

## Share what you learned

The spec gets better from being used. If you or your agent hit a problem that others would meet too, please share it. [Open an issue](https://github.com/dburles/on-location/issues), or ask your agent to draft one. Say:

- what went wrong, or took too long
- why, as far as you know
- what would have to be true in any project to avoid it
- which version you used, and roughly what kind of app it was for

Issues are public, so leave out anything private. They're more useful than pull requests here, as a lesson has to be made general, and tried, before it goes in. A fix for one framework is welcome as evidence, but the spec will only take what's true of any project.

## Write a spec like this

On Location is a seed: a spec that stays the same, while what grows from it takes the shape of your project. To write one of your own, start with [Seedbed](https://github.com/dburles/seedbed).

## Licence

[MIT No Attribution](LICENSE). Use it, change it and build on it however you like, with no need to credit anyone.
