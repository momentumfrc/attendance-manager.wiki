# Updating Dependencies
As time passes, dependencies will have security patches which should be included in the project.
Luckily, the process of updating dependencies is made relatively simple by the `composer` and `npm` package managers.
## Steps
1. Open the repository in Visual Studio Code. Make sure the devcontainer is opened (see the Development Environment Setup [instructions](https://github.com/momentumfrc/attendence-manager/wiki/Development-Environment-Setup#visual-studio-code)).
1. Open a bash shell (see the Integrated Terminal [instructions](https://code.visualstudio.com/docs/editor/integrated-terminal))
1. Navigate to the attendence-api subfolder:
   ```
   cd attendence-api
   ```
1. Update composer packages
   ```
   composer update
   ```
1. Update node packages
   ```
   npm update
   ```
1. Verify that you didn't break anything
   ```
   php artisan test
   ```
1. Commit and push the changes
   ```
   git add ..
   git commit -m "Update dependencies"
   git push
   ```


<!-- todo: instructions for updating attendence-client subfolder -->