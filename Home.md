Windhawk lets you customize Windows and the programs that run on it with mods. A mod is a single C++ file. Windhawk compiles it and loads it into the processes it targets, where it changes their behavior, usually by hooking functions.

The mods in the [Windhawk catalog](https://windhawk.net/mods) come from this repository, and anyone can submit one. This wiki covers submitting mods and updates. For writing a mod, see the [Windhawk wiki](https://github.com/ramensoftware/windhawk/wiki), starting with [Creating a new mod](https://github.com/ramensoftware/windhawk/wiki/Creating-a-new-mod).

Pages:

* [Submission checklist](Submission-checklist) - things that often come up in reviews.
* [Overlap with existing mods](Overlap-with-existing-mods) - what to do if a similar mod is already in the catalog.
* [Adapting reviews to the AI era](Adapting-reviews-to-the-AI-era) - how new submissions are prioritized for review, and how users can try unreviewed mods.

## Submitting a new mod

1. Write and test the mod in Windhawk. See [Creating a new mod](https://github.com/ramensoftware/windhawk/wiki/Creating-a-new-mod).
2. Search the [catalog](https://windhawk.net/mods) for similar mods. If there is one, read [Overlap with existing mods](Overlap-with-existing-mods) first.
3. Go through the [Submission checklist](Submission-checklist).
4. Open a pull request that adds a single file, `mods/<mod-id>.wh.cpp`, where `<mod-id>` is the mod's `@id`.
   * `@github` must be the GitHub profile of the account that opens the pull request.
   * `@twitter` is optional. If you set it, you must own the account, and the CI check explains how to verify it.
   * Without `@license`, the mod is submitted under [the MIT license](https://opensource.org/licenses/MIT). If you use third-party code, specifying the right license is your responsibility.
   * Keep the pull request template and fill in its "Mod authorship" section.
5. Get the pull request reviewed: comment `/ai-review`, fix what it finds, and repeat until you're happy with the result. Then comment `/ready-for-reviewer` to hand it over to a human reviewer. See [Mod submission review process](https://github.com/ramensoftware/windhawk/wiki/Mod-submission-review-process).

Choose the mod id carefully: it can't be changed after the mod is submitted.

## Updating a mod

1. Open a new pull request that changes only `mods/<mod-id>.wh.cpp`.
2. Increase `@version`.
3. Write the changelog in the pull request description, between the `<!-- changelog:start -->` and `<!-- changelog:end -->` markers of the template. It's published as the mod's changelog, so write it for users: a list of what changed since the released version.
4. Use the same review process as for a new mod: `/ai-review`, then `/ready-for-reviewer`.

A merged pull request can't take more changes. For the next update, open a new one.

## Who can update a mod

Each mod has a single author: the person who submitted it, whose GitHub profile is in `@github`. Only the author can submit updates to the mod, and the CI check verifies that the pull request comes from that GitHub account. If others contributed, credit them in the readme, not in `@author`.

If you renamed your GitHub account, mention it in the pull request. The records are updated manually.

To change a mod that isn't yours:

* Offer the change to its author. Open an issue in this repository with the [feature request or bug report](https://github.com/ramensoftware/windhawk-mods/issues/new/choose) template and tag the author, or open a pull request in the author's own repository if they develop the mod there. The author then submits the update.
* If the author declines or doesn't reply, you can submit your version as a new mod. See [Overlap with existing mods](Overlap-with-existing-mods) for the conditions.

## Creating a pull request

1. [Fork](https://docs.github.com/en/get-started/exploring-projects-on-github/contributing-to-a-project) this repository.
2. In your fork, create a branch and add or edit the mod file. You can do it in git or [in the browser](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files). Use a separate branch for each pull request.
3. [Create a pull request from your fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork) to the `main` branch of this repository.

To change an open pull request, push more commits to its branch. Don't open a new pull request for each change. If a pull request isn't ready for review, [convert it to a draft](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/changing-the-stage-of-a-pull-request).
