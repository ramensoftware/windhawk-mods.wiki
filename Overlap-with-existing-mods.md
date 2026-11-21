The catalog works best with one mod per purpose. When several mods do nearly the same thing, users have to try each one to find out how they differ, and fixes and features get split between them instead of reaching everyone. So when a submission largely duplicates a mod that's already in the catalog, the preferred outcome is to improve the existing mod.

This page applies to new mods that duplicate an existing mod or make a variant of it, such as a fork, an extended version, a fix, or a simpler version.

## Before you submit

Search the [catalog](https://windhawk.net/mods) for mods that do the same thing, including ones with different names. The AI review also checks for overlap and lists the closest mods it finds.

## What you need to do

If your mod overlaps with an existing mod, do one of the following, and say in the pull request which one you did.

### Option 1: Explain why it should be a separate mod

In the pull request description, explain how your mod differs from each similar mod, and why the difference doesn't fit in the existing mod. Reasons that can justify a separate mod:

* **It's different in concept.** It solves a different problem, or serves a different use, even if parts of it look similar.
* **It's a completely different implementation, with different tradeoffs.** For example, it works in cases the existing mod can't handle, at a cost the existing mod's users wouldn't want, so the two can't reasonably be options of one mod.

Reasons that aren't enough on their own:

* **It's simpler or has fewer options.** Users who want fewer options can leave the settings of the existing mod at their defaults.
* **It fixes a bug in an existing mod, or adds a feature to it.** That's an update to the existing mod. Offer it to the author (option 2).
* **It's a fork with extra features.** If everyone who extends a mod publishes the result as a new mod, the catalog becomes impossible to navigate.
* **It combines features of other mods.** There's an endless number of possible combinations. A mod built around one idea can still make sense if it adds something none of those mods offer.
* **It's a variant that could be an option,** such as a different style, language or region.
* **The author might not accept it.** Ask them (option 2).

Also say briefly in the readme how the mod differs from the similar mods, since users will have the same question.

### Option 2: Offer your contribution to the existing mod's author

Contact the author of the existing mod in one of the following ways:

* Tag them in your pull request. Their GitHub profile is the mod's `@github`.
* Open an issue in this repository with the [feature request or bug report](https://github.com/ramensoftware/windhawk-mods/issues/new/choose) template, and tag them.
* Open a pull request in the author's own repository, if they develop the mod there.

Describe what you'd like to add, and link to your code.

If the author accepts, work with them to get the changes into their mod. Only the author can submit updates to it, and they can credit you in the readme. Close your pull request once the changes are in.

Proceed with your own submission only if:

* the author explicitly declined your contribution, or
* the author didn't reply within 14 days of your contact.

In your pull request, link to where you contacted the author (the comment, issue or pull request), and say what came of it.

## What happens next

The reviewer makes the final decision. Meeting the conditions above is required, but doesn't guarantee that the mod is merged. A near-duplicate of a mod that's actively maintained can still be declined.

The AI review flags overlap even when you've explained it. That's expected: whether the explanation is enough is up to the reviewer.
