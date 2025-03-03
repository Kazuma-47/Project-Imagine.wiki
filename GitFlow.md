## Git structure
since this is will be a short project all subbranches will be directly merged into the main branch.\
At the end of every sprint the main branch will be used to create the build that will be tested. 
seperate temporary branches will be made and deleted once no longer used.
The releases that we will provide will support windows.

## Branch name convention
When creating a new feature a branch is needed to make since we dont want to apply changes to development directly.\
this branch will have the prefix of `feature/` to indicate that this is a feature

When needing to modify something on the dev branch there should be a seperate hotfix branch on the requested change with the prefix `hotfix/`

When adding a new asset related to Art the branch should be created with the prefix `art/`

When a asset needs some modifcation a branch should be made with the prefix `artfix/`

## Branch procedures 
When creating a branch never work in the main scenes of the project. To prevent merge conflicts make sure to work in a copy of the scene you want to work in. And before making a pull request make sure to update the branch from main and make sure all the files are in the correct folder.
