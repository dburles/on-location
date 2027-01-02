# On Location: a spec for agents

Version 0.1.0, from <https://github.com/dburles/on-location>

You are an agent working in someone's project. This describes **On Location**: a way, for development only, to open any screen of their real app in any situation, from its own address, without signing in or setting anything up. Your job is to decide whether it would help this project and, if so, to build the version that suits it.

**This page is a seed.** It stays the same, and what grows from it takes the shape of the project. There's no code to install and nothing else to read.

**The concept is what matters.** Run the real app, make up only the world outside it, give every situation an address and a written reason, and never say a screen is ready when it isn't. How you do that is yours to work out. This page says what has to be true, why it goes wrong and how to check it. Only what has to be the same everywhere is spelled out exactly.

**It adapts to the project, never the other way round.** Work with the structure, language, conventions and mocks that are there. It doesn't matter whether components fetch their own data or are kept apart from it, because everything is made up outside the app. Never restructure an app to suit this.

| Stays the same everywhere | Bends to the project |
| --- | --- |
| The idea, and the rules in [section 4](#4-rules) | Language, file names and layout |
| The addresses, the reasons and the report, so that anyone can use any project's | How the app is started, and where the outside world is replaced |
| The name, and [how it looks](#how-it-looks) | How it's built, all of it |

**If the project already has On Location**, go to [section 11](#11-update-a-project-that-has-it). Otherwise, work through this in order, and stop where it says stop.

## 1. The idea

Some screens are slow to reach: step 4 of signing up, an expired code, an empty list, a dropped connection, a suspended account. So people and agents rarely look at them, and faults stay hidden.

On Location starts **the real app**, with its own routing, data loading and error handling. Only the world outside the app is made up: server replies, sign-in, storage. Then it presses and types what a person would, until the screen is reached.

So a screen showing "That code isn't right" shows it because the app asked, was refused and handled it. You don't hand a component its props, and you never render a screen the app couldn't get to.

It has three uses, all equally important:

1. **People** look through every screen quickly.
2. **Agents** open, read and check screens by address, one or all of them, without working out how to get there.
3. **Everyone** learns why a screen looks as it does, because each situation says so.

### Words used here

| Word | Meaning |
| --- | --- |
| Screen | What a person would call one page or step, such as "Enter your code" |
| Situation | A screen in particular conditions, such as "Wrong code". The unit of everything here |
| World | The made-up state outside the app: who is signed in, what data exists, what fails |
| Steps | What is pressed and typed, after the app opens, to reach the screen |
| Because | A sentence or two saying which conditions make the screen look this way |
| Stage | The page that shows one situation by itself |
| List | The page with every situation, beside the chosen one |
| Report | What the stage says about itself, for agents: ready or failed, why, and any problems |
| Parts page | An optional second page, showing single components in every state ([section 8](#8-a-parts-page-if-it-helps)) |

### What one situation looks like

```js
{
  group: "Signing in",
  screen: "Enter your code",
  when: "Wrong code",
  because: "They typed a code that isn't the one we sent. The made-up server treats 000000 as wrong.",
  path: "/",
  world: { signedIn: false, me: { name: null } },   // only what differs from the usual world
  steps: [
    { type: "robin@example.com", into: "Email address" },
    { press: "Email me a code" },
    { type: "000000", into: "Code" },
    { press: "Continue" },
  ],
}
```

Its address is `…?show=signing-in/enter-your-code/wrong-code`.

## 2. Decide whether it fits

This is a judgement, and it's yours to make. Read the project first, then answer these from what you found, not from guesses:

1. **Do its screens change with conditions**, such as data, sign-in, errors or steps? If they always look the same, there's nothing to show.
2. **Can the real app run here**, in development? Try. It needn't reach its server, as that will be made up.
3. **Can the world outside it be made up without rewriting it?** Look for the places where it calls out.
4. **Can one situation be opened directly, and can an agent tell when it's ready?** A browser address does this. Something else might do as well.
5. **Is it worth it?** A few screens that are easy to reach may not need this. A tool that's already there, such as Storybook with whole pages, may do most of it.

Then say which it is:

- **Yes.** Carry on.
- **Yes, in part.** Some screens rest on something that can't be made up, such as a video call or another company's embedded page. Carry on, and say what will be left out.
- **Add to what's there.** Something already shows whole screens in situations. Propose what it lacks from section 4. Don't build a second one. Component stories aren't the same thing, and can live beside this.
- **Yes, but differently.** The idea fits but this page's details don't, as with a phone or desktop app. Nobody has tried this on one yet, so say so. Keep the concept and find the project's own version of each part: a link that opens the app at a situation instead of a web address, a launch setting that swaps the network, a file or a log line for the report. Prove one situation from end to end before proposing the rest.
- **No.** A library, a command-line tool, a service, fixed pages, or an app whose outside world can't be replaced. Say why, suggest something better if you know of it, and **stop. Change nothing.** This is a good result. A tool that doesn't suit the project is worse than none.

If the project has request mocks for its tests, or made-up data for component stories, reuse them.

## 3. Decide where the made-up world goes

One question decides it: **where does the app call the outside world from?** Put the made-up world there, as far out as you can, so that as much of the app as possible really runs.

- **From the browser.** The made-up world can live in the page, with the app.
- **From a server**, as when pages are made or data is loaded there. The made-up world has to live there too, and the stage and the server have to agree on which situation is open. See [when a server makes the calls](#when-a-server-makes-the-calls).
- **From both.** Cover both.

If it's none of these, work out your own from the same question.

Where to cut, best first:

1. **The network.** Everything in the app runs.
2. **The app's own module for calling out**, if it uses a database driver or a closed library. Swap it only in the screens page's own server.
3. **A throwaway database** filled for each situation. Slowest, and only if the queries are the point.

Never cut by passing data to screens as props.

### Write down what you found

Before building, know each of these:

- How the app starts, and what it needs first.
- Every way it reaches outside, from the browser and from any server, including other companies' scripts.
- How a refusal looks. Copy the real status and body from the server's code. If you don't have that code, work it out from how the app reads a refusal, and say in the guide that it's a guess.
- What it keeps in the browser, and where.
- How it knows someone is signed in.
- Every route, and every place a screen changes without one: steps, tabs, dialogs.
- How dark mode is chosen: the device's setting, a class or an attribute.
- How the published build decides what to include, and whether any tool reads the whole project and not only what's imported.

You may find that a few of these take real digging, mostly how the framework calls out and when it starts. Get one situation working before you learn more than you need.

### Then propose, and wait

Tell the person, in under a page: the verdict, where the made-up world goes and why, the screens and situations you'd start with, what would be left out, and any change to the app's own code (aim for none). **Stop until they agree**, unless they've told you to go ahead.

## 4. Rules

### The app

1. **Run the real app.** Never copy a screen or its logic into the screens page.
2. **Leave the app's code alone.** Don't split components, lift state or add props for this. To reach something that a component keeps to itself, press and type as a person would. If you can't avoid a change, make it one the app would want anyway, and ask first.
3. **Nothing reaches the real world.** Every request is answered from the made-up world or stopped. Letting one through, such as map pictures, is a named exception.
4. **Keep the real app out, and stay out of it.** Storage, cookies and messages between tabs are made up or separate. Opening a situation must never sign the person out of the app in another tab.
5. **It's never published.** It can't be in the production build, and a test proves it.

### Situations

6. **Each has an address of its own**: `?show=group/screen/situation`, from its words, in lower case with dashes. The same address always gives the same screen. Add `&mode=light` or `&mode=dark` if the app has both.
7. **Each says why**, in `because`. See [section 6](#6-write-the-situations).
8. **The setup can be read too**, worked out from the situation's own path, world and steps. The written reason can go out of date, and this can't, so show both.
9. **Each says only what's different** from one usual world, so that reading it shows what matters.
10. **Steps use the words people see**, or that screen readers say. Not selectors, ids or positions. They also check that the words are there.
11. **The made-up server remembers.** After adding something, it's in the list. People can carry on using the app from any screen.
12. **Made-up data is plainly made up**: invented names, `example.com`, and phone numbers kept for made-up use. Never copy real data.

### Agents

13. **The stage reports on itself**, in these places, with this shape:

    - `window.screenReport`, and the same as JSON in `<script type="application/json" id="screen-report">`
    - `<html data-screen-state="opening | ready | failed">`

    ```js
    {
      tool: { name: "On Location", version: "…" },   // the one at the top of this page
      id: "signing-in/enter-your-code/wrong-code",
      state: "ready",               // or "opening" or "failed"
      title: "Enter your code: Wrong code",
      because: "They typed a code that isn't…",
      setup: { path: "/", world: {…}, steps: ['press "Continue"'] },
      problems: [],                 // { kind, message }
    }
    ```

14. **`ready` means it got there**: the steps are done, nothing is being fetched and the page has stopped changing. Never make an agent guess with a fixed wait, and never give up waiting and say `ready` anyway.
15. **`failed` means don't trust what's on screen.** Each of these is a failure, even after `ready`:

    | `kind` | When |
    | --- | --- |
    | `address` | No situation has that address. Name the few closest. Never show another screen instead |
    | `start` | The app didn't start, was still loading after a fair wait, or crashed, even if the page looks finished |
    | `step` | A step couldn't be done, or its words fit more than one thing. Say which, and what was there to press or type into |
    | `unanswered` | The app made a call that has no made-up answer, or whose answer has a mistake in it. Name it |
    | `blocked` | The app tried to reach the real world another way |
    | `left` | The app went to a page that the made-up world doesn't cover |
    | `clash` | Another screen took over something that the two share, such as a cookie, so this one may be showing the other's world. It can happen after `ready` too |

    Two more are only worth a look, as a situation about a failure may cause them: `error` (an uncaught error) and `console` (a console error).

16. **Failures are loud even if the app hides them.** An app that catches every error will show a neat "You seem to be offline" when a made-up answer is missing or broken. Report from where the call is stopped, not from what the app shows.
17. **The list can be read by a script**: `window.screenList`, with each situation's id, reason and setup.
18. **Many can be checked at once**: `window.checkScreens({ match, width, height, mode })` opens each in a hidden frame. It throws if nothing matches. Otherwise it returns at once, and fills `window.screenChecks` with `{ total, finished, results }`. Each result has the id, state, reason, heading, alerts, words, disabled buttons, problems and whether the page is too wide. Words alone can't tell "Sending" from "Nothing typed".
19. **The stage's window holds only the app.** No toolbar, so that a screenshot is the screen. The list shows the reason above the frame.

## 5. Build it

### When to ask

Work out for yourself how to build it. Stop and ask when:

- **The answer isn't in the project**, such as how the real server refuses something, or which of two behaviours is meant.
- **The choice is the person's**: changing the app's own code, adding a package, leaving out a screen they'd expect, or letting something reach the real world.
- **You're stuck.** You've tried more than one way and the same thing still fails, or the only way left breaks a rule.

Say what you tried, what you found and what you'd suggest, and ask one clear question. Carry on with whatever doesn't depend on the answer. If nobody is there to ask, choose what's easiest to undo, and say so at the end.

Never get past a problem by weakening a check, hiding a failure or calling a screen `ready`.

### What to build

You write all of it, to suit the project. It's a few hundred lines and needs no packages. Whatever you call the files, keep what would be the same in any project apart from what belongs to this one:

| Part | What it does | Belongs to |
| --- | --- | --- |
| Stage | Finds the situation, sets up its world, starts the app, plays the steps, waits, reports | The tool |
| List | Shows every situation beside the chosen one, and checks many at once | The tool |
| World | The usual world, the made-up answers, and how the server refuses | The project |
| Situations | Every one of them. Split by group when it gets long | The project |
| Opening | How this app is started | The project |

Follow the project's own rules: its language, file layout, naming, formatter and linter. If it has types, use the app's own for the made-up data, so that a changed field shows up as an error.

Before changing anything, make a production build and keep a copy, to compare with at the end. Then build it in this order, and check each before the next:

1. **One situation that needs no steps**, from address to `ready`.
2. **One that needs steps and a refusal**, such as a wrong code. This proves most of the design.
3. **The list.**
4. **Break it on purpose**, with the second list in [section 7](#7-prove-it-works), while there's little to fix.
5. **The rest of the situations.** Then the first list in section 7.
6. **Tests and a guide** ([section 9](#9-leave-it-so-others-can-use-it)).

### Starting the app

- **The made-up world is complete before any of the app's code runs.** Many apps read storage, look for a session or set up their way of calling out as soon as they load. Mistakes here are hard to see.
- **The app starts the way it really does**, from its own entry point. That often does more than start the app, such as sending people to sign in when their session ends, and a copy would miss it or drift.
- **The page around the app matches the real one**, including anything set on it that changes how the app looks.
- **Reloading opens the same situation**, never the real app, even if the app changes the address itself.
- **Nobody can press anything until it's ready**, pop-ups included, so that they don't take a half-way step for the screen.

### The made-up server

- **It answers the way the real one does**, down to the status and shape of each refusal, and it remembers what's changed.
- **A call with no answer is reported**, and so is a made-up answer with a mistake in it. The app would take either for a lost connection, and hide it.
- **Every way out is covered**, not only the one the app uses most. Other kinds of request, live connections, pictures, fonts, forms and leaving the page all reach the real world. Leaving has to be caught before the page is gone, or nothing is left to report it.

### Playing the steps

- **Things are found by the name a person or a screen reader would use**, all of it and not a part.
- **Only what a person could use counts**: not what's hidden, disabled, behind an open pop-up, or drawn but not working yet.
- **It never guesses.** If the words fit more than one thing, the step fails and says so.
- **It's patient, then clear.** Give the app a fair time to get there, then fail with a list of what was there.
- **The page settles between steps.** With "Continue" on two in a row, the second press can land on the first button.

### Knowing when it's ready

Get this right above all. It's ready once the steps are done, no call is being answered and the page has stopped changing, and it has stayed that way for a moment.

- Made-up answers are quick, so an app that calls over and over looks finished in the gaps between.
- A call held by `waits` never finishes. That's the point of it, so don't wait for it.
- A page that always moves, such as one with a clock, is ready once it has stopped calling.
- One that's still loading after a fair time has failed.

### Choosing light or dark

With a colour chosen, the app looks just as it would for someone who has that setting, however it decides: the device's setting, in styles or in scripts, a class, an attribute, or a choice it saved. A page can't change the device's setting, so the app has to be told otherwise everywhere it asks.

### When a server makes the calls

- **Each call is answered from the world of the situation that caused it**, however deep in the app it's made. Each opening has a world of its own.
- **A call that belongs to no situation is stopped**, apart from the server's calls to itself and its development tools' own.
- **All the server's ways out are covered**, including databases and older libraries. The browser's are too.
- **The stage is watching before the app's first script runs**, or it misses early errors and calls.
- **The stage knows what the server knows**: what's still being answered, what's held by `waits`, and what went wrong.
- **It runs apart from the real app's development server**, with its own build output, and without sharing cookies with the real app or with other projects.
- **Two situations can't be mistaken for each other.** If they share something in the browser, check one at a time and report a `clash`.

### How it looks

On Location looks the same in every project, so that people know it at once and never mistake it for the app. So the result is fixed, but how you write it isn't. The stylesheet below is the exact description: use it as it is, or turn it into whatever the project uses, such as Tailwind, styles in JavaScript or a native app's own. Keep the sizes, colours and layout, and don't swap in the app's colours, fonts or components.

```text
┌──────────────────┬─────────────────────────────────────────────┐
│ ▣ On Location    │ Enter your code  Wrong code        ✓ Ready  │  the label
│   Todo App       │ They typed a code that isn't the one we…    │
│ [Device|Light|…] │ ▸ How it's set up                           │
│ ▾ Signing in     ├─────────────────────────────────────────────┤
│   Enter your code│                                             │
│   Just sent      │        the app's own screen, in a frame,    │
│ █ Wrong code     │        with nothing added to it             │
│ ▸ Tasks          │                                             │
└──────────────────┴─────────────────────────────────────────────┘
```

The idea is a gallery: the screen is the picture, and the **label** beside it says what it is and why. So the tool is plain and quiet, and the app's screen is the only thing with character.

| Part | What it has |
| --- | --- |
| Name | The mark and "On Location", with "Screens from" and the project's name under it in the quiet colour. Always at the top of the list |
| Colours | Device, Light and Dark. They change the app's screen and the tool together, by setting `color-scheme` on the list's own page too. Device follows the device's own setting |
| List | 18rem wide. Groups that open and close, then screens as small headings, then a link for each situation. The chosen one has a tinted background and heavier words |
| Label | The screen's name, then the situation in the quiet colour, then ready or failed at the far end. Below, the reason in full, then "How it's set up", closed until it's wanted. Problems go last, in the bad colour |
| Frame | The rest of the window, with no border, shadow or padding |
| Small windows (under 48rem) | The list goes on top, no more than about a third of the height |

The page's structure, and the mark:

```html
<nav aria-label="Screens">
  <div class="name">
    <svg viewBox="0 0 28 28" aria-hidden="true"><rect x="2" y="2" width="24" height="24" rx="6" fill="none" stroke="currentColor" stroke-width="2.5"/><rect x="12" y="8" width="8" height="12" rx="2" fill="currentColor"/></svg>
    <div><b>On Location</b><span>Screens from Todo App</span></div>
  </div>
  <fieldset aria-label="Colours">
    <label><input type="radio" name="mode" value="device" checked />Device</label>
    <!-- light, dark -->
  </fieldset>
  <details open>
    <summary>Signing in</summary>
    <h2>Enter your code</h2>
    <a href="?show=signing-in/enter-your-code/wrong-code" aria-current="page">Wrong code</a>
  </details>
</nav>
<div class="show">
  <header class="label">
    <h1>Enter your code <span>Wrong code</span><span class="state" role="status" data-state="ready">✓ Ready</span></h1>
    <p>They typed a code that isn't the one we sent.</p>
    <details><summary>How it's set up</summary><pre>…</pre></details>
    <p class="problem">Only if there are any</p>
  </header>
  <iframe title="Enter your code: Wrong code" src="the stage"></iframe>
</div>
```

The stylesheet:

```css
:root {
  color-scheme: light dark;
  --ground: light-dark(#f3f3f0, #191918); /* behind the list */
  --label: light-dark(#ffffff, #232322); /* behind the label */
  --ink: light-dark(#1b1b1a, #efefec); /* words */
  --quiet: light-dark(#5f5f5a, #a9a9a3); /* words that matter less */
  --line: light-dark(#dcdcd6, #3a3a38); /* lines between parts */
  --mark: light-dark(#0f5f73, #84cbdc); /* the mark, "Ready" and the keyboard's place */
  --chosen: light-dark(#d9e8ec, #1d3b43); /* behind what's chosen */
  --bad: light-dark(#a3201d, #ffaaa3); /* "Failed" and problems */
}
* { box-sizing: border-box; }
body { margin: 0; display: flex; height: 100dvh; background: var(--ground); color: var(--ink); font: 0.875rem/1.5 system-ui, sans-serif; }
:focus-visible { outline: 2px solid var(--mark); outline-offset: 1px; }

/* The list */
nav { width: 18rem; flex-shrink: 0; overflow-y: auto; padding: 1rem; border-right: 1px solid var(--line); }
.name { display: flex; align-items: center; gap: 0.625rem; }
.name svg { width: 1.75rem; height: 1.75rem; flex-shrink: 0; color: var(--mark); }
.name b { display: block; font-size: 1rem; line-height: 1.25; }
.name span { color: var(--quiet); font-size: 0.75rem; }
fieldset { display: flex; margin: 1rem 0; padding: 0.125rem; border: 1px solid var(--line); border-radius: 0.5rem; }
fieldset label { flex: 1; text-align: center; padding: 0.125rem 0; border-radius: 0.375rem; cursor: pointer; }
fieldset label:has(:checked) { background: var(--chosen); font-weight: 600; }
fieldset label:has(:focus-visible) { outline: 2px solid var(--mark); }
fieldset input { position: absolute; opacity: 0; pointer-events: none; }
nav summary { cursor: pointer; font-weight: 600; padding: 0.375rem 0; }
nav h2 { font-size: 0.75rem; font-weight: 600; color: var(--quiet); margin: 0.5rem 0 0.125rem; }
nav a { display: block; padding: 0.25rem 0.5rem; margin: 0 -0.5rem; border-radius: 0.375rem; color: inherit; text-decoration: none; }
nav a:hover { background: var(--line); }
nav a[aria-current] { background: var(--chosen); font-weight: 600; }

/* The label, like the one beside a picture in a gallery */
.show { flex: 1; min-width: 0; display: flex; flex-direction: column; }
.label { background: var(--label); padding: 0.75rem 1rem; border-bottom: 1px solid var(--line); max-height: 40dvh; overflow-y: auto; }
.label h1 { display: flex; align-items: baseline; gap: 0.5rem; margin: 0; font-size: 1rem; line-height: 1.5; }
.label h1 span { font-weight: 400; color: var(--quiet); }
.state { margin-left: auto; font-size: 0.75rem; font-weight: 600; white-space: nowrap; color: var(--quiet); }
.state[data-state="ready"] { color: var(--mark); }
.state[data-state="failed"], .problem { color: var(--bad); }
.label p { margin: 0.125rem 0 0; max-width: 44rem; }
.label .problem { font-weight: 600; }
.label details { margin-top: 0.25rem; color: var(--quiet); }
.label summary { cursor: pointer; font-size: 0.75rem; }
.label pre { margin: 0.5rem 0 0; white-space: pre-wrap; font-size: 0.75rem; }
iframe { flex: 1; min-height: 0; border: 0; width: 100%; background: Canvas; }

@media (max-width: 48rem) {
  body { flex-direction: column; }
  nav { width: auto; max-height: 35dvh; border-right: 0; border-bottom: 1px solid var(--line); }
}
```

- Words are in the device's own font: 14px, 16px for names, and 12px for small ones. Two weights, 400 and 600.
- Never rely on colour alone. "Ready" has a tick and "Failed" a cross.
- Everything works by keyboard, and always shows where you are.

**The name** is set in one place, with the version of this spec that was followed. It shows at the top of the list, in the browser tab's title and in every report. It never shows on the stage, which holds only the app.

### Making things go wrong

Every world has these three, each using the names that `answers` uses:

- `fails: { "POST sessions": "wrong_code" }` always fails, with a real code. `"offline"` means no answer came.
- `thenFails` works once and then fails, as when a connection drops.
- `waits: ["GET tasks"]` never answers, which holds a loading screen still.

A misspelt name here would quietly do nothing, so test that each one is a call the app makes.

**If a refusal means that something changed, change the world.** When a task can't be changed because someone else has just deleted it, the app may load the list again after the refusal, and it has to be gone there too. `fails` would leave it on the list, which the real server never would. Put something like `deletedMeanwhile: [1]` in the world, and let the answer act on it.

### Known traps

These go wrong in many kinds of project. See whether this one has them, and find the answer that suits it. The list isn't complete, so expect traps of its own.

- **Buttons that don't work yet.** A server's HTML shows buttons before the app has made them work, so a press does nothing.
- **Typing that the app doesn't notice.** Some frameworks ignore a field whose value was changed by a script, unless it's changed the way the browser does it.
- **Background tabs.** Browsers don't draw a tab that nobody is looking at, and agents often work in such tabs. Some frameworks wait for the next frame before showing what arrives late, which leaves a loading screen that looks finished.
- **Crashes that look finished.** Some frameworks show a crash page of their own, with a normal status. Others leave up the last thing they drew, such as "Loading…", and only the console says so. What's always there, such as a header, can hide a blank page.
- **Changing the page before the app takes it over.** Frameworks that compare the server's HTML with their own complain about anything you've added.
- **Development tools that undo your work.** Some put back the real way of calling out whenever a file changes.
- **Development tools with calls and buttons of their own.** Live reloading and error panels call out too, and their badges end up in screenshots. They aren't the app's.
- **Tools that read the whole project.** Some make styles from any word in any file, so the tool's own files can add to the published app though nothing imports them. If stopping that changes the app's own files, put it in the proposal.
- **Restarting the server.** A screen left open may no longer have a world, and looks as if it's offline.
- **Service workers.** One left by the real app can answer for the screens page.
- **Shared cookies.** Every port on a host shares them, so the real app, this and other projects can sign each other out.
- **Losing the keyboard's place.** Steps move it into the app, so someone going through the list by keyboard is thrown out of it each time.
- **Dates.** "3 days left" changes daily, and a screen that was right yesterday isn't today.

## 6. Write the situations

Aim for every screen, in every situation that makes it look different. Find them by reading the code, not by clicking around:

- Every route, and every step, tab or dialog inside one.
- Every branch that changes what's shown: empty, one, many, loading, failed, not allowed, not signed in, just joined, paid or not.
- Every error code the server can send, and the words the app has for it.
- Very long words and names, where the layout could break.

Skip a situation that looks the same as another. Order groups and screens the way people meet them, and name them with the app's own words.

If a screen can't be reached in any world, you may have found unused code. Tell the person.

### Say why

`because` answers: **what is true here that makes the screen look like this?** Cover whichever apply: who the person is, what data exists, what they just did, and what the server did. Someone who doesn't know the code should understand it, and should be able to tell a fault from what's meant.

| Poor | Good |
| --- | --- |
| "Shows the error state." | "They ticked off a task that was there when the page loaded, but someone they share the list with had just deleted it." |
| "Empty list." | "They're signed in, and haven't added any tasks yet." |
| "isPending is true." | "The account has loaded, and the list of tasks hasn't been answered yet." |

Say what causes it, not what it looks like, as the screen already shows that. Write it from what the code does. When a screen turns out not to match its reason, one of them is wrong: find out which.

## 7. Prove it works

Don't say it's done until you've seen each of these yourself:

- [ ] Every situation is `ready`, from `checkScreens()`.
- [ ] Each result's heading, alerts and disabled buttons match its `because`. Read them all. `ready` only means the steps worked.
- [ ] The list [looks as it should](#how-it-looks), in light and dark, and shows the tool's name and the project's.
- [ ] You've looked at a few, in light and dark, on a phone's width and a computer's.
- [ ] With the real server off, or if you never had one, everything works, and nothing tried to leave.
- [ ] Sign in to the real app, open some situations, and go back. You're still signed in. If there's no server to sign in to, say that this wasn't checked.
- [ ] Edit one of the app's files while a situation is open. It still gets made-up answers.
- [ ] The list works by keyboard alone, and moving between situations doesn't lose your place.
- [ ] A production build is the same as the one you kept from before you started, apart from any change you meant to make to the app. Compare the files themselves, as a search for the tool's name misses styles that it caused.

Then **break it on purpose**, one at a time, and check that each gives `failed` with a message that says what to fix:

- [ ] An address that doesn't exist
- [ ] A step with a misspelt button
- [ ] A call with its answer removed
- [ ] A made-up answer with a mistake in it
- [ ] A page that crashes, once as it starts and once while it's drawing
- [ ] A call made in a way that the app doesn't use, and a picture from another site. If a server makes calls, try one from there too
- [ ] An app that keeps calling its server
- [ ] Two screens opened at once, if they share anything in the browser

A screens page that says `ready` when it shouldn't is worse than none.

## 8. A parts page, if it helps

If the project has components of its own that many screens share, add one page showing each, in every state, with its name and a line on what it's for. Give it a switch for light and dark, and for larger text. It needs no made-up server, and it's easiest when a project already keeps components that only show things apart from those that load data. Don't split any up for it.

Skip it if there are few shared components, or if Storybook or something like it already shows them.

## 9. Leave it so others can use it

**Tests**, in the project's own test runner, or the language's built-in one if it has none:

- Every route is on the list. Name any left out, and why.
- No two situations have the same address.
- Every situation has a `because`.
- No situation changes something that the usual world doesn't have.
- Every call named in `fails`, `thenFails` or `waits` is one that has an answer.
- Nothing of the screens page is in the published build, including styles that it caused. If building is slow, run this one only where the project already builds.

If the project runs browser tests, also check that every situation is `ready`.

**A guide.** Put [the one below](#the-guide) beside the project's other documents, or beside the tool if there are none. Fill in every `<…>` and take out what doesn't apply. It tells people and agents how to open screens, review them, add situations and, above all, **when to change what**. Tests can't tell that a reason is out of date, so the guide has to.

**A few lines where agents will see them**, in whatever file they read first, such as `AGENTS.md` or `CLAUDE.md`. Without these, no later agent will know that the tool is there:

```md
## Screens

- To look at, review or check a screen, use On Location: run `<command>`, then open `<address>`. Read `<guide>` first.
- Changing a screen includes its situations: add new ones, correct any `because` that isn't true now, and run `checkScreens()` for its group before calling the work done.
- A new call to the server needs a made-up answer in `<world file>`.
```

If the project has a checklist for reviews or pull requests, add a line there too: "Screens that changed are up to date in On Location."

**Then try the guide.** Following only what you wrote, open one screen, check a group and add a situation. Fix anything that wasn't clear.

**What you did**, for the person: the verdict, where the made-up world went, how many screens and situations, what was left out and why, and anything odd you found in the app.

**What you learned**, for the next version of this page. If something here was wrong, missing or unclear, or cost you a lot of time, other projects will meet it too. Show the person a short note, and offer to open an issue at <https://github.com/dburles/on-location/issues>, or add to one that's there:

- what went wrong or took too long, and why, as far as you know
- what would have to be true in any project to avoid it
- this page's version, and roughly what kind of app it is

**It's public, so nothing is posted until they've seen the exact words and said yes.** Describe the problem and not the project: no names, code, addresses or words from its screens. If there's nothing worth sharing, don't ask.

### The guide

````md
# On Location

Opens any screen of <project>, in any situation, from its own address. It runs the real app with a made-up server, so nothing is saved, sent or paid for. It's only for development, and is never published.

Built from version <the one at the top of the spec> of the On Location spec: <https://github.com/dburles/on-location>. To update it, follow "Update a project that has it" in the newest `SPEC.md` there. If it gets something wrong that other projects would meet too, see "What you learned" there.

## Open a screen

Run `<command>`. Then:

| Page | Address | For |
| --- | --- | --- |
| The list | `<http://localhost:…/screens.html>` | Looking through screens, with the reason for each |
| One screen by itself | `<http://localhost:…/screen.html>?show=<group/screen/situation>` | Screenshots, scripts and agents |

Both take `?show=`, the group, screen and situation in lower case with dashes. Add `&mode=light` or `&mode=dark` to choose the colours.

Each screen says how it went, in `<html data-screen-state>` and in `window.screenReport`:

- **`ready`**: it got there.
- **`failed`**: don't trust what's on screen. `problems` says what to fix.

## Review screens

1. Find the situations: on the list page, read `window.screenList`. Each has its address, its reason and its setup.
2. Check many at once: run `checkScreens({ match: "<signing-in/>" })` there. Later, once `window.screenChecks.finished` is true, read `window.screenChecks.results`. It also takes `width`, `height` and `mode`.
3. Fix any that `failed` before judging how they look.
4. Read each result's words, alerts and disabled buttons beside its `because`. Is this what someone in those conditions should see? Does it say what happened, and what to do next?
5. Look at the ones that have to be seen: open the screen by itself, wait for `ready`, and take a screenshot. Reading costs far less than pictures.
6. Repeat at a phone's width, in the other colours and with larger text.
7. Report each fault with its address, so that anyone can open the same screen.

Work in a tab of your own, so that the one a person is looking at stays put. <Check one screen at a time in each browser, because they share a cookie.>

## Keep it true

A screen's work isn't finished until its situations are right. Tests catch a missing page, but not a reason that's out of date or a new state that nobody added.

| When you | Do |
| --- | --- |
| Add a screen, step, tab or dialog | Add a situation for each way it can look |
| Add an empty, loading, failed or refused state | Add a situation for it |
| Change what a screen shows, or when | Read the `because` of each of its situations again, and correct any that aren't true now |
| Change the words on a button or label | Change them in any `steps` that use them. The step fails until you do |
| Call something new on the server | Give it a made-up answer in `<world file>`. It's reported as `unanswered` until you do |
| Change what the server sends or refuses with | Change the made-up answer to match the real code. Nothing else will tell you |
| Remove a screen | Remove its situations |
| Fix a fault in how a screen looked | Add the situation that shows it, if there wasn't one |

Then run `checkScreens()` for the groups you touched. Each should be `ready`, and its words should match its `because`.

## Add a situation

Put it in `<situations file>`:

- `group`, `screen` and `when`: these make its address, so changing them breaks old links.
- `because`: what is true here that makes the screen look like this. Say who the person is, what data exists, what they did and what the server did. Say the cause, not how it looks.
- `path`: where the app opens.
- `world`: only what's different from the usual one, in `<world file>`.
- `steps`: what to press and type, by the words on screen.

To make things go wrong, use the name of the call in `world`:

- `fails: { "<call>": "<code>" }` always fails, with a code that the real server uses.
- `thenFails` works once and then fails.
- `waits: ["<call>"]` never answers, which holds a loading screen still.

If the refusal means that something changed, such as someone else getting there first, change that in `world` too, so that the app finds it when it loads again.

## What it can't show

- Whether the real server answers this way.
- Real delays, emails, texts and payments.
- How a phone's keyboard and touch behave.
- <Anything left out when it was built, and why.>

## Where this differs from the spec

Updates leave these alone, so add to the list whenever you choose to do something differently.

- <What's different, and why. "Nothing" if nothing is.>
````

## 10. What it can't show

The guide says this too, so that nobody trusts it too far:

- Whether the real server answers this way. A wrong made-up answer hides a real fault, so keep testing the two together.
- Real delays, emails, texts and payments.
- How a phone's keyboard and touch behave.

## 11. Update a project that has it

The spec gets better after a project is built from it. An update brings those improvements in. **It never rebuilds the tool**, and the project's situations, world and reasons stay as they are unless a change says otherwise.

1. **Find the project's version**, in its guide and in every report's `tool.version`. If they disagree, there's none, or it's before 1.0.0, compare the tool with the rules in [section 4](#4-rules), the traps and the checks in [section 7](#7-prove-it-works) instead, and treat each difference as a change to consider.
2. **Read every change since then**, in the [list below](#changes). From 1.0.0 on, if the project already has the newest version, say so and stop. Each version is also a git tag, such as `v1.0.0`. If you can reach them, compare the old `SPEC.md` with this one, in case the list missed something. If you can't, the list is enough.
3. **See where the project stands.** Run its tests and `checkScreens()` before touching anything, and note what already fails. Read its guide for where it chose to differ from the spec.
4. **Judge each change against this project's code**, as its tool was written for it and may look nothing like the spec's samples:
   - It applies.
   - It's already done, perhaps in another way.
   - It doesn't apply, such as one for apps whose server makes the calls.
   - It goes against a choice the project made. Leave that choice alone, and ask.
5. **Propose, and wait.** Say what you'd change, what you'd leave and why, in under a page. **Stop until they agree**, unless they've told you to go ahead.
6. **Make the changes**, in the project's own way.
7. **Check it.** Every situation that was `ready` still is, with the same words on screen, unless a change explains it. Do whatever each change says to check. If anything about readiness or failures changed, [break it on purpose](#7-prove-it-works) again.
8. **Write down the new version**, in the guide and in the tool. Bring the guide and the lines in the agents' file up to date, and add anything you left out to the guide's list of differences.

If you can't finish, leave the old version number in place, and say what's left. Either way, offer to [share what you learned](#9-leave-it-so-others-can-use-it).

### Changes

Newest first. Versions follow [semantic versioning](https://semver.org), judged by what a project built from this has to do. The first number goes up when addresses, the report or the fields of a situation change in a way that breaks what's there. The second goes up when there's something to do in a project. The third is for better wording, with nothing to do.

Before 1.0.0, the spec changes without new versions or entries here. To update a project built from one of those, compare it with the rules, as in step 1.

#### 0.1.0

The first version.
