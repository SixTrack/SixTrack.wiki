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

        git checkout -b feature_branch
        git push --set-upstream origin feature_branch

* Commit changes and/or merge from upstream

        git checkout feature_branch
        git merge master
        < make modifications >
        git add ...
        git commit ...

* Push commits to origin

        git push

* Create pull request from the website and wait until is merged
* Delete feature branch

        git branch -d <feature_branch>
        git push origin --delete <feature_branch>
        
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
      ctest -R <regexp>


