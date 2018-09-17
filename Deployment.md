# Deploying a new version of Apps SDK

1. Make sure you've mentioned all important changes in the `CHANGELOG.md` file under the correct version of the SDK. If not, log them now.

2. Increment the version number in the `package.json` file.

3. Push your changes to the `development` branch.

4. Create a pull request from `development` to `master` and wait for the request being merged (or merge it yourself, if you have the rights).

5. Open a terminal, jump to `vscode-apps-sdk` repository and check out the `master` branch.

6. Run `vsce package` command. (If you don't have installed vsce yet, you can get it by calling `npm i -g vsce`)

7. The extension package with extension `.vsix` will be created in the root directory of the extension.

8. Open `Manage Extensions` tab on VSCode Marketplace and upload the new version through the `Update` option next to the extension name.