# On Location

See every screen of your app, in every situation, without the work of getting there.

Error messages, empty lists, expired codes and step 4 of signing up are slow to reach, for people and agents alike. So they rarely get looked at, and faults in them go unnoticed. On Location runs your real app with a made-up server, goes straight to any of them, and says why it looks the way it does. It's for development only, and is never part of what you publish.

There's no package to install. It's a **seed**: one [spec](SPEC.md) that your coding agent reads, and then builds the version that fits your project.

The name is from film: shooting on location means in the real place, not on a set.

## What you get

- **A list** of your screens in each situation, with the chosen one beside it. Run your project, open the list and click through.
- **The reason for each**: who the person is, what data exists and what just happened.
- **An address for each**, with a clear "ready" or "failed". An agent can check all of them in one call.
- **Tests** that notice a page missing from the list, and keep the tool out of what you publish.
- **A guide** in your project, so that later agents know how to use it and when to update it.

## Use it

Ask your agent, from inside your project:

```text
Download https://raw.githubusercontent.com/dburles/on-location/main/SPEC.md, read all of it rather than a summary, and follow it on this project.
```

It first decides whether this would help your project. If not, it says why and stops. If so, it proposes a plan for you to agree to.

Use an agent that can run your project and open it in a browser. Expect a real piece of work, and not a quick install: it writes the tool, then describes your screens one by one.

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

## Update it

A project can take in what's new without starting again. Ask your agent:

```text
Download https://raw.githubusercontent.com/dburles/on-location/main/SPEC.md, read all of it rather than a summary, and update this project's On Location to the newest version.
```

It reads what has changed since your version, and proposes what suits your project. It leaves your own choices alone, and your situations too unless a change needs them to be different.

## How is this different from Storybook?

Storybook is for building and documenting components. On Location is for seeing the screens of your real app, as people get them.

- **Your app does the work.** Routing, sign-in and data loading are your app's own, so there's nothing to recreate. You make up the outside world once, and each situation only says what's different.
- **It's made for agents as well as people.** Each screen says when it's ready and whether it can be trusted, so an agent can review them all by itself.

## Add-ons

Each add-on is a spec of its own, for something that not every project needs. Set up On Location first.

### Compare

Change a button on one screen, and you may have changed it on ten others. [Compare](COMPARE.md) finds out. It's visual regression testing, without the chores.

When a change is finished:

1. **Your agent says what should change**, before it looks: which screens, and how.
2. **Code compares every screen**, before and after, at phone and computer sizes, in light and dark.
3. **A fresh agent judges what differs**, as whoever made the change sees what they meant to do.
4. **You get only what needs a decision**, and often that's nothing.

For example, you ask for a solid red Delete button in the box that asks "Are you sure?". The box changes, as predicted. So does the button on the page behind it, because the two share a style. Nobody predicted that, so you get one question: did you want both?

Most visual regression tests leave you with saved pictures to keep up to date, and piles of differences to approve. With Compare:

- **The changes you meant don't need approving**, as they were predicted. One that should have happened and didn't is caught too.
- **Differences are grouped by cause.** If one edit alters forty screens, that's one thing to look at.
- **There are no pictures to look after.** Both sets are made fresh each time, then thrown away.

It only says what changed, and not whether a screen was right to begin with. To add it, ask your agent:

```text
Download https://raw.githubusercontent.com/dburles/on-location/main/COMPARE.md, read all of it rather than a summary, and follow it on this project.
```

## Share what you learned

The spec gets better from being used. If you or your agent hit a problem that others would meet too, [open an issue](https://github.com/dburles/on-location/issues). Say what went wrong or took too long, why, what would avoid it in any project, and which version you used.

Issues are public, so leave out anything private. They're more useful than pull requests here, as a lesson has to be made general, and tried, before it goes in.

## Write a spec like this

To write a seed of your own, start with [Seedbed](https://github.com/dburles/seedbed).

## Licence

[MIT No Attribution](LICENSE). Use it, change it and build on it however you like, with no need to credit anyone.
