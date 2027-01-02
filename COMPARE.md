# On Location: Compare, an add-on for agents

Version 0.1.0, from <https://github.com/dburles/on-location>

You are an agent working in a project that already has **On Location**. This describes an add-on for **visual regression testing**: seeing what a change to the app did to how its screens look, including the ones nobody meant to change. Your job is to decide whether it would help here and, if so, to build the version that suits the project.

**This page is a seed.** It says what has to be true, why it goes wrong and how to check it. How you do it is yours to work out. It relies only on what's the same in every On Location: addresses, `screenList`, the report and each situation's `because`.

**If the project doesn't have On Location**, stop, and say that it's needed first. **If it already has this add-on**, go to [Update](#update).

## The idea

A change to one screen can quietly alter another. Tests read words and logic, so they miss a button that moved or a colour that leaked. Nobody looks through every screen after every change.

On Location can already open every screen and say when it's ready. So say which screens the change should alter, take a picture of every screen before and after, and look only at what differs and what should have.

**Code finds the differences, and an agent or a person judges them.** Code is exact, and costs nothing to run. Judging takes an understanding of what the screen is for, and the situation's `because` gives that. An agent that looks at every picture is slow and costly, and overlooks small changes.

**A person's attention is the scarcest thing here.** Show people differences that don't matter, and they stop looking, then wave through the real fault with the rest. Most changes should leave them nothing to review.

For example, a change should make the button on the sign-in page darker, and alter nothing else. Six of the seven sign-in screens differ, as predicted. The seventh doesn't, so the work isn't finished. An empty list, which shares the button, differs too. Nobody had thought of that one, and now someone decides whether it's right.

**It happens before the change goes up for review.** Whoever makes the change, usually an agent, predicts, compares, has the result judged, and fixes what's wrong.

| Word | Meaning |
| --- | --- |
| Before | The app as it was where this work began, and not just at the last commit |
| After | The app as its files are now, including those that aren't committed |
| Prediction | Which situations the change should alter, and how, written before comparing |
| Difference | A situation whose two pictures don't match |
| Surprise | Anything that doesn't match the prediction, or a page that's now wider than its window |

## Decide whether it fits

- Is it a web app? This is written for those, and talks of browsers, windows and cookies. The idea should carry over to a phone or desktop app that has On Location, but nobody has tried it, so say so. Keep the rules, find the project's own version of each part, and prove it on one situation before proposing the rest.
- Is every situation `ready`? If not, fix that first. This is only as good as the screens it compares.
- Do several screens share styles or components? If each stands alone, looking at the one you changed may be enough.
- Can the app before the change run on this computer, as well as the app after it?
- Does the project have visual regression tests already? If so, build on them, or leave them be.

If it wouldn't help, say why, and change nothing.

## Propose, and wait

Tell the person, in under a page: how you'd take and compare pictures, anything that would have to be installed, which sizes and colours you'd cover, about how long a run would take, and that a second agent judges what differs. Use what the project already has if it can do the job. Try things out first if you need to, and leave nothing behind. **Stop until they agree**, unless they've told you to go ahead.

## Rules

### The pictures

1. **The same situation always gives the same picture.** Whatever moves or varies by itself has to hold still: the time, anything random, animations, a blinking cursor, which field or button has the keyboard, fonts and pictures that arrive late. Otherwise every run is full of differences that mean nothing.
2. **Every run checks its own noise**, by taking before twice, and after twice wherever the two differ, as a change can bring in something that varies. Report a screen that won't hold still once, as a fault to fix. Don't show it as a difference, and don't call it the same, as it could be hiding one.
3. **Hold things still from outside the app.** Never change the app so that its picture is easier to take, and never hide a part of a screen without saying so.
4. **Only a `ready` screen is compared.** One that failed is reported as failed, and never as a match.
5. **Before and after are taken in the same way**: the same computer, browser, size and colours. Text is drawn differently from one computer to the next.
6. **Before is made fresh from the project's history**, and not kept as pictures. Kept pictures go out of date, and then get replaced without anyone looking.
7. **Getting the earlier app never disturbs the person's work**: their files, their branch and anything they have running stay as they are.
8. **A run isn't altered by edits made while it's going.** Otherwise some pictures show one version of the change, and some another.

### What to compare

9. **Compare every situation**, in each size and colour. A wrong guess at what a change could reach is silent, and the surprises are in the screens that nobody expected to change.
10. **Only if the person finds that too slow, add a smaller check** for use while working. It says what it left out, compares everything if the change reached further than it seemed, and never stands in for the full one.

### Say what you expect first

11. **Predict before comparing**: which situations should change, how, and why. Work it out from what the change is meant to do, and write it down before seeing any result. Written afterwards, it only describes what happened.
12. **If a person made the change by hand**, an agent writes the prediction from the code change, still before comparing, and says that it did. Code doesn't say what was meant, so ask if that isn't clear.
13. **A screen that should have changed and didn't is a surprise too.** A list of differences never shows it, and it often means that the work isn't finished.
14. **A prediction is never altered to fit the result.** If it was wrong, say so, as that's worth knowing.

### The result

15. **Every situation ends up as one of these**, so that none goes missing: the same, different, new, removed, failed, won't hold still or, in a smaller check, left out.
16. **The report is words, and the pictures go when the run ends.** Say what differs well enough to decide from, with the situation's address and its `because`. Anyone can make the before and after of one situation again, in one step. If the `because` or the setup changed too, say so, as that may be the whole reason.
17. **A short summary comes first**, with everything that someone has to act on. The details are kept apart, for whoever needs them.
18. **A page that has become wider than its window is a surprise, even where a change was predicted.** Pictures only say that it differs, and not that it's a fault.
19. **Nothing is ignored silently.** If tiny differences are let through, say how tiny. If part of a screen is left out, say which.

### Judging

20. **Whoever made the change is never its only judge.** They see what they meant to do. An agent that starts fresh, with the change, the prediction and the results, sees what's there.
21. **Each surprise and each difference is judged** as one of three, with a reason:

    | Judgement | When |
    | --- | --- |
    | Expected | It was predicted, or the code change explains all of it, and the screen still suits its `because` |
    | Unexpected | Nothing explains it, it should have changed and didn't, or the screen no longer suits its `because` |
    | Unsure | It can't be told from what's here |

    Being predicted isn't enough. A change that was meant can still leave words that don't fit, can't be read or aren't true. Something that wasn't predicted but is judged as expected is still pointed out.
22. **Only a person accepts one that's unexpected or unsure.** Never change the app, a situation or a limit to make a difference go away. Fixing a real fault is different: fix it, then compare again. Write down what the person decides, and about which situations, so that nobody asks them twice about the same change.
23. **Differences are judged and reported by cause, not by screen.** A hundred screens may differ in one way, because of something they share. Say what caused it, and how many it reached. Look at enough of them to be sure, and judge any that the cause doesn't fully explain by itself.
24. **Look at as little as will settle it**: changed words first, then the part that differs, then the whole screen.
25. **A person sees only what needs a decision.** It says what's being asked, and why. The rest is summed up in a line.
26. **If far more differs than was predicted, stop and ask** before judging them all.

## Build it

Ask when the choice is the person's, such as adding a package, or when you've tried more than one way and the same thing still fails.

1. **Hold one screen still.** Take it twice with no change, and get two pictures that match.
2. **Do the same for every situation.** Most of the work is here, so do it before anything else, and read [Holding still](#holding-still) first.
3. **Compare two versions of the app.**
4. **Check the result against a prediction.**
5. **Report and judge.**

Keep it with the project's On Location, apart from the app, and out of what's published.

### Holding still

It's easy to lose a lot of time here by looking in the wrong place.

- **The app may not be the cause.** When all that differs is a few pixels, by an amount nobody could see, suspect how the browser draws: with graphics hardware, or in pieces at the same time. Look for a way to make it draw the same each time before looking for a fault in the app.
- **Don't let small differences through instead.** It's tempting when they're all tiny, and it hides real ones.
- **A clean run proves little.** Something that flickers rarely can pass several full runs, then turn up later as a false alarm. Take the situations that have ever wobbled many times over, by themselves. It's quicker than full runs, and shows whether a fix worked.
- **Change one thing at a time**, and measure on that one situation.
- **Screens opened at the same time affect each other**, through the keyboard, storage and how busy the computer is. Keep each apart.
- **A slow run is a sign too.** If a picture takes far longer than the screen does to open, something is still moving or being waited for.

### What goes wrong

- **Something near the top grows, and everything below it moves.** The whole screen seems to differ, when one thing did. Pictures alone may not show what started it, but each thing's words, styles and place will. Compare those from the start, as they're also what makes it possible to group by cause.
- **Screens longer than the window.** A change below the fold is missed if the picture stops there.
- **The two versions share something**, such as storage, a cookie or a cache, so one shows up in the other.
- **The packages aren't what the project asks for.** They may be out of date, shared with another copy through a link, or changed by this very change. Then one side runs on the wrong ones.
- **Something you add ends up in what's published.** Even a document can, if the project's build reads every file.
- **The app has moved on since the report.** Then seeing a difference again shows something else, so say so.
- **On Location itself changed.** Then a difference may come from the tool, and not from the app.

## Prove it works

Check that yours was built correctly, and not whether the idea works. A handful of runs is enough. If a check fails, fix it and test that area properly before moving on.

**With no change made:**

- [ ] Every situation is the same, several runs in a row, and again after the time has moved on.
- [ ] The person's files, branch and running servers are as they were, even when a run is stopped partway.
- [ ] A production build is the same as it was before you started.

**Then plant changes in a throwaway copy**, as many to a run as can be told apart. Write them down as something you can run again. These three runs cover it:

- [ ] **Separate changes, each on a different screen.** Each is reported by itself, on the right screens and no others:
  - one that was predicted
  - one that nobody predicted, which is a surprise
  - one that was predicted and not made, which is a surprise
  - a very small move, of the size you'd want to be told about
  - one low down on a long screen
  - something near the top that gets taller, reported as that and not as everything below it
- [ ] **One change to something that every screen shares**, predicted everywhere, which makes pages too wide for a phone. It's reported as one cause, and the width is a surprise.
- [ ] **Situations that can't be compared.** Each is listed as what it is, and none as a difference:
  - one that fails
  - one that varies by itself, and one that only varies after the change
  - one added and one removed

**Last, try what comes after a run:**

- [ ] Any difference can be seen again from what the report says, and shows the same before and after.
- [ ] A fresh agent, following only your instructions, judges one of these runs and finds the fault in it.
- [ ] When the person's answer about that fault is written down, they aren't asked again.

A comparison that says nothing changed when something did is worse than none.

## Leave it so others can use it

- **In On Location's guide**, add how to run it, how to write a prediction, how to read the result, how to see one difference again, what it ignores, and that only a person accepts what's unexpected or unsure. Record this page's version, and anything you chose to do differently.
- **Say when to use it**: once, when a change that could alter how a screen looks is finished and the project's own tests pass, before it goes up for review. It should never hold up the work in between. Changes that can't reach a screen, such as to documents or tests, don't need it. Put this where agents look first, as nothing else will remind them.
- **Say what to do about false alarms.** If someone is asked to look at a difference that means nothing, that's a fault in this tool. Fix its cause then, as real use finds these better than testing does.
- **Tell the person** what a full run covers and how long it took, which screens wouldn't hold still, and anything you couldn't check.

**What you learned**, for the next version of this page. If something here was wrong, missing or unclear, or cost you a lot of time, other projects will meet it too. Show the person a short note, and offer to open an issue at <https://github.com/dburles/on-location/issues>, or add to one that's there:

- what went wrong or took too long, and why, as far as you know
- what would have to be true in any project to avoid it
- this page's version, and roughly what kind of app it is

**It's public, so nothing is posted until they've seen the exact words and said yes.** Describe the problem and not the project: no names, code, addresses or words from its screens. If there's nothing worth sharing, don't ask.

## What it can't do

- Say whether a screen was right to begin with. It only says what changed.
- Notice something that no situation shows.
- Show how the app looks on a browser or device that it wasn't run on.
- Judge how something moves.

## Update

To bring a project that has this up to date, never rebuild it, and leave its own choices alone. Before 1.0.0, compare it with the rules and checks above, and treat each difference as a change to consider. Note what already fails, propose, and wait. Then make the changes, run the checks again and record the version.

### Changes

Newest first. Versions work as they do in On Location's own spec, and are this page's own.

#### 0.1.0

The first version.
