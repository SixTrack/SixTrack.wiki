# Release tags

When announcing a new SixTrack version, the commit should be tagged with the version number i.e. "v4.5.123" and the correct date. The [tags are found here](https://github.com/SixTrack/SixTrack/releases).

Note the format of each tag/release note:
```
Version 4.5.123:
 * Features
 * Bugfixes
 * etc.
```

When adding a tag to a release which covers multiple commits in `master`, be sure to mention all the changes, not just those in the release you are tagging.

To add a tag to a commit:
 1. `git tag -a "v4.5.123" SHASUM_OF_THE_COMMIT`
 2. Type in the text of the tag
 3. `git push origin v4.5.123`

To get the date correctly, use the inner part of the loop written below, i.e.:
```
tag=v4.5.123
COMMIT_HASH=$(git rev-list -1 $tag)
GIT_COMMITTER_DATE="$(git show $COMMIT_HASH --format=%aD | head -1)" git tag -a -f $tag -m"$tag" $COMMIT_HASH
```
Do this before pushing the tag.

## Setting or fixing the date of a tag
To fix the date on a committed release, please see http://stackoverflow.com/questions/21738647/change-date-of-git-tag-or-github-release-based-on-it

Personally, I found this snippet of BASH code very useful - but **DO NOT RUN THE FULL LOOP AS IT WILL OVERWRITE ALL TAGS, AND PROBABLY DELETE ALL RELEASE NOTES**:
```
# Loop over tags
git tag -l | while read -r tag
do

    # get the commit hash of the current tag
    COMMIT_HASH=$(git rev-list -1 $tag)

    # get the commit date of the tag and create a new tag using
    # the tag's name and message. By specifying the environment
    # environment variable GIT_COMMITTER_DATE before this is
    # run, we override the default tag date. Note that if you
    # specify the variable on a different line, it will apply to
    # the current environment. This isn't desired as probably
    # don't want your future tags to also have that past date.
    # Of course, when you close your shell, the variable will no
    # longer persist.
    GIT_COMMITTER_DATE="$(git show $COMMIT_HASH --format=%aD | head -1)" git tag -a -f $tag -m"$tag" $COMMIT_HASH


done

# Force push tags and overwrite ones on the server with the same name
git push --tags --force
```

One may of course drop the loop and use it on a single `$tag`, and drop the `--force` push, if one does this before pushing the tag. NOTE: The script above removes any "commit message" for the tag, but this can be added afterwards using the GitHub GUI. To do this, simply set the tag variabe (i.e. `tag=v4.5.14` if this is the tag you want to modify) and then run the two commands inside the loop (copy-paste into terminal).

In order to push the new tags, use `git push --follow-tags`.