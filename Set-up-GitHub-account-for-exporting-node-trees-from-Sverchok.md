# Introduction

Sverchok allows you to export your node tree setups to `.json` file, to be imported again. If you want, you may share it by use of any pastebin service, or by use of github's gist service.

To share your node trees, Sverchok has a function to automatically post exported `json` to gist.github.com service. This is a very nice and widely used feature, but since some time GitHub requires authentication for gist creation. Thus, to use this feature, you have to

1. get GitHub account
2. set up your GitHub account to enable automate gists creation
3. set up Sverchok to tell it about your GitHub account.

# Get GitHub Account

To create GitHub account, press "Sign up for GitHub" at the https://github.com/ page. For more information about GitHub accounts, please visit [GitHub Help](https://help.github.com/en).

# Set up your GitHub Account

To allow automated gists creation, you have to create a so-called "personal access token". For that, you have to navigate to your [Personal Access Tokens settings](https://github.com/settings/tokens). You may access the same page by going to [GitHub settings page](https://github.com/settings/profile)

![](https://user-images.githubusercontent.com/284644/66766618-f18d9080-eec7-11e9-99ea-455ba12fd2b7.png)

then use the sidebar to go to "Developer Settings"

![](https://user-images.githubusercontent.com/284644/66766834-83959900-eec8-11e9-9ad7-6c6f6fa30ca5.png)

and then go to "Personal Access Tokens"

![](https://user-images.githubusercontent.com/284644/66766836-83959900-eec8-11e9-8e57-683e574d3589.png)

At that page, click "Generate new token" and allow the newly created token to create gists:

![](https://user-images.githubusercontent.com/284644/66766619-f18d9080-eec7-11e9-8894-98280c1021e4.png)

GitHub will provide you with a hexadecimal string (something like `0123ABCDE...`). Copy that string and store it safely.

# Tell Sverchok about your GitHub account

To configure Sverchok to publish gists by use of your GitHub account:

1. Launch Blender
2. Go to Preferences (Edit -> Preferences) dialog and find Sverchok preferences under "Add-ons" section.
3. In Sverchok preferences, specify your GitHub access token:

![](https://user-images.githubusercontent.com/284644/66767646-54802700-eeca-11e9-8998-33fac28e33a9.png)

Now you should be able to export node tree setups to GitHub gist service by use of "Export to gist" button in the node editor's N panel.