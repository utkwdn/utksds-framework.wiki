We have a GitHub workflow set up to automatically publish a distribution version of the UTK shared design system framework to NPM.js. This happens on the creation of a new release version on GitHub. To execute this process:

* Click Create a New Release on the repository homepage.
* Create a new tag with a new version number.
* Give the release a title based on the new version.
* Add any necessary release notes. We recommend a combination of manually entered notes and auto-generated notes.
* Click Publish Release.

This kicks off the workflow. The workflow installs the main branch on a GitHub runner, then executes the dist script. It publishes the results of the dist script output to NPM.js.

**NOTE:** The version number in package.json **must** be a new version from what is on NPM.js for the publish to execute successfully.
