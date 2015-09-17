Given by the schedule on the [Mozilla Wiki](https://wiki.mozilla.org/RapidRelease/Calendar) there are new Firefox releases each 6 weeks. This means that in those time periods the different branches are getting merged. In the case of our Firefox UI tests we do exactly the same and follow this procedure. Each following chapters describe what has to be done to actually merge the branches.

## Merge mozilla-beta > mozilla-release

```bash
git checkout mozilla-beta && git reset --hard     # Checkout source branch and reset it
git pull upstream mozilla-beta                    # Pull latest changes from upstream repository
git tag RELEASE_BASE_`date +%Y%m%d`               # Create merge tag
git push --tags upstream                          # Push merge tag to source branch

git checkout mozilla-release && git reset --hard  # Checkout target branch and reset it 
git pull upstream mozilla-release                 # Pull latest changes from upstream repository
git rebase mozilla-beta                           # Rebase the code against the source branch
git pull upstream mozilla-release                 # Pull again to merge in differences after rebase
                                                  # Test the changes with the latest Firefox Beta
(git commit -a)                                   # Only necessary in case of merge conflicts
git tag FIREFOX_RELEASE_%VERSION%                 # Create merge tag
git push upstream mozilla-release                 # Push merged commits to the upstream repository
git push --tags upstream                          # Push merge tag to target branch
```

## Merge mozilla-aurora > mozilla-beta

```bash
git checkout mozilla-aurora && git reset --hard   # Checkout source branch and reset it
git pull upstream mozilla-aurora                  # Pull latest changes from upstream repository
git tag BETA_BASE_`date +%Y%m%d`                  # Create merge tag
git push --tags upstream                          # Push merge tag to source branch

git checkout mozilla-beta && git reset --hard     # Checkout target branch and reset it 
git pull upstream mozilla-beta                    # Pull latest changes from upstream repository
git rebase mozilla-aurora                         # Rebase the code against the source branch
git pull upstream mozilla-beta                    # Pull again to merge in differences after rebase
                                                  # Test the changes with the latest Firefox Dev Edition
(git commit -a)                                   # Only necessary in case of merge conflicts
git tag FIREFOX_BETA_%VERSION%                    # Create merge tag
git push upstream mozilla-beta                    # Push merged commits to the upstream repository
git push --tags upstream                          # Push merge tag to target branch
```

## Merge master > mozilla-aurora

```bash
git checkout master && git reset --hard           # Checkout source branch and reset it
git pull upstream master                          # Pull latest changes from upstream repository
git tag AURORA_BASE_`date +%Y%m%d`                # Create merge tag
git push --tags upstream                          # Push merge tag to source branch

git checkout mozilla-aurora && git reset --hard   # Checkout target branch and reset it 
git pull upstream mozilla-aurora                  # Pull latest changes from upstream repository
git rebase master                                 # Rebase the code against the source branch
git pull upstream mozilla-aurora                  # Pull again to merge in differences after rebase
                                                  # Test the changes with the latest Firefox Nightly
(git commit -a)                                   # Only necessary in case of merge conflicts
git tag FIREFOX_AURORA_%VERSION%                  # Create merge tag
git push upstream mozilla-aurora                  # Push merged commits to the upstream repository
git push --tags upstream                          # Push merge tag to target branch
```

## Merge Conflicts
In case of any merge conflict when doing a rebase, please check if the mentioned bug in the commit message of the questionable changeset has already been fixed (cherry-picked) for the current version of Firefox. If that is the case you can simply `rebase --skip` the patch. 

But if you actually see a merge conflict during the 2nd pull command, the conflict has to be manually fixed. Best here is to compare the code online in the Github repository to ensure that the resolution of the conflict is correct. Don't forget to commit the changes afterward.