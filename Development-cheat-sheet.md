# Setting up (to do once)

* Install `git`
* Sign-up GitHub account
* Set ssh keys
* Fork SixTrack repository
* Set upstream repository

        # Set upstream repository
        git remote add upstream git@github.com:SixTrack/SixTrack.git


# For each development
* Update origin/master from upstream

        # Update origin/master from upstream
        git fetch upstream
        git checkout master
        git merge upstream/master
        git push

* Create local branch and origin/branch

        git checkout -b feature_x
        git push --set-upstream origin update_physics_manual

* Commit changes and/or merge from upstream

        git merge master
        < make modifications>
        git add ...
        git commit ...

* Push commits to origin

        git push

* Create pull request

# Update origin/master from upstream

       git fetch upstream
       git checkout master
       git merge upstream/master
       git push





