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

* Create local branch (named e.g. "fix_bug")  and add it to origin

        export BRANCH="fix_bug"
        git checkout -b $BRANCH
        git push --set-upstream origin $BRANCH

* Commit changes and/or merge from upstream

        git checkout $BRANCH
        git merge master
        < make modifications >
        git add ...
        git commit ...

* Push commits to origin

        git push

* Create pull request from the website and wait until is merged
* Delete feature branch

        git branch -d $BRANCH
        git push origin --delete $BRANCH
        
# Contribute to someone else's pull request

The recipient (e.g. kyrsjo ) has to allow  maintainers  to push in the pull request

       git remote add kyrsjo git@github.com:kyrsjo/SixTrack.git
       git fetch kyrsjo
       git checkout kyrsjo/BEAMBEAM-EXP
       git checkout -b BEAMBEAM-EXP
       git push --set-upstream kyrsjo BEAMBEAM-EXP


 # Perform tests

Make sure you are in SixTrack directory
      
      ./cmake_six BUILD_TESTING
      cd *TESTING* #see last line
      ls SixTest #see available tests
      ctest -R <regexp>


