## Breaking Changes

In Sept 2019 we announced the deprecation of Foodcritic in favor of our Cookstyle cookbook linting tool. In this release of Chef Workstation we will no longer bundle the Foodcritic utility. Since the deprecation of Foodcritic we've added over 200 Chef Infra-specific rules to Cookstyle, far surpassing the functionality of Foodcritic. Running the Foodcritic command will now result in an error message pointing the user to Cookstyle instead.

Additionally, we've removed the Stove binary, which was included in Chef Workstation, but not added to the default path. The main historical advantage of `stove` over `knife supermarket share` was the pruning of files from the artifacts that were uploaded to Supermarket such as test files. This functionality was added to the `knife supermarket share` command so `stove` is no longer necessary for uploading artifacts. 


Chef Infra Client 16.7.61

git 2.28 -> 2.29.2

Test Kitchen 2.7.2 -> 2.8

Habitat 1.6.56 -> 1.6.181

Fauxhai 8.4 -> 8.6

kitchen-google 2.0.3 -> 2.1.0

Removal of Stove and Foodcritic