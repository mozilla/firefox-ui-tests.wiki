Given by the schedule on the [Mozilla Wiki](https://wiki.mozilla.org/RapidRelease/Calendar) there are new Firefox releases each 6 weeks. This means that in those time periods the different branches are getting merged. In the case of our Firefox UI tests we do exactly the same and follow this procedure. Each following chapters describe what has to be done to actually merge the branches.

## Merge mozilla-beta > mozilla-release

```bash
# Checkout source branch and reset it
git checkout mozilla-beta && git reset --hard     
# Pull latest changes from upstream repository
git pull upstream mozilla-beta                    
# Create merge tag
git tag RELEASE_BASE_`date +%Y%m%d`               
# Push merge tag to source branch
git push --tags upstream                          

# Checkout target branch and reset it 
git checkout mozilla-release && git reset --hard  
# Pull latest changes from upstream repository
git pull upstream mozilla-release                 
# Rebase the code against the source branch
git rebase mozilla-beta                           
# Pull again to merge in differences after rebase
git pull upstream mozilla-release                 
# !! Test the changes with the latest Firefox Beta !!
# Only necessary in case of merge conflicts                                                
(git commit -a)                                   
# Create merge tag
git tag FIREFOX_RELEASE_%VERSION%                 
# Push merged commits to the upstream repository
git push upstream mozilla-release                 
# Push merge tag to target branch
git push --tags upstream                          
```

## Merge mozilla-aurora > mozilla-beta

```bash
# Checkout source branch and reset it
git checkout mozilla-aurora && git reset --hard   
# Pull latest changes from upstream repository
git pull upstream mozilla-aurora                  
# Create merge tag
git tag BETA_BASE_`date +%Y%m%d`                  
# Push merge tag to source branch
git push --tags upstream                          

# Checkout target branch and reset it 
git checkout mozilla-beta && git reset --hard     
# Pull latest changes from upstream repository
git pull upstream mozilla-beta                    
# Rebase the code against the source branch
git rebase mozilla-aurora                         
# Pull again to merge in differences after rebase
git pull upstream mozilla-beta                    
# !! Test the changes with the latest Firefox Dev Edition !!
# Only necessary in case of merge conflicts
(git commit -a)                                   
# Create merge tag
git tag FIREFOX_BETA_%VERSION%                    
# Push merged commits to the upstream repository
git push upstream mozilla-beta                    
# Push merge tag to target branch
git push --tags upstream                          
```

## Merge master > mozilla-aurora

```bash
# Checkout source branch and reset it
git checkout master && git reset --hard           
# Pull latest changes from upstream repository
git pull upstream master                          
# Create merge tag
git tag AURORA_BASE_`date +%Y%m%d`                
# Push merge tag to source branch
git push --tags upstream                          

# Checkout target branch and reset it 
git checkout mozilla-aurora && git reset --hard   
# Pull latest changes from upstream repository
git pull upstream mozilla-aurora                  
# Rebase the code against the source branch
git rebase master                                 
# Pull again to merge in differences after rebase
git pull upstream mozilla-aurora                  
# Test the changes with the latest Firefox Nightly
# Only necessary in case of merge conflicts
(git commit -a)                                   
# Create merge tag
git tag FIREFOX_AURORA_%VERSION%                  
# Push merged commits to the upstream repository
git push upstream mozilla-aurora                  
# Push merge tag to target branch
git push --tags upstream                         
```

## Merge Conflicts
In case of any merge conflict when doing a rebase, please check if the mentioned bug in the commit message of the questionable changeset has already been fixed (cherry-picked) for the current version of Firefox. If that is the case you can simply `rebase --skip` the patch. 

Example for merging mozilla-aurora into mozilla-beta for Firefox 42:
> Applying: Bug 1167126 - Fix testCheckAboutPrivateBrowsing for correct window and tab handling. r=jmaher
Using index info to reconstruct a base tree...
M	firefox_ui_tests/functional/private_browsing/test_about_private_browsing.py
Falling back to patching base and 3-way merge...
Auto-merging firefox_ui_tests/functional/private_browsing/test_about_private_browsing.py
CONFLICT (content): Merge conflict in firefox_ui_tests/functional/private_browsing/test_about_private_browsing.py

Here the patch already got cherry-picked for Firefox 42, so no merge conflicts have to be fixed but the patch can be marked to be skipped.

But if you actually see a merge conflict during the 2nd pull command, the conflict has to be manually fixed. Best here is to compare the code online in the Github repository to ensure that the resolution of the conflict is correct. Don't forget to commit the changes afterward.