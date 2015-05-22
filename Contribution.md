### Contributing to the project as developer

#### Accessing the project contents with GIT
HTTP protocol: 

* Use the http address in the home directory of the project to pull/push contents.
* Pushing is limited to 1MB (per push) by default. To extend this to 500MB on your client, use "git config --global http.postBuffer 524288000".
* To avoid reentering your username and password, have a look [here](https://confluence.atlassian.com/display/STASH/Permanently+authenticating+with+Git+repositories)

SSH protocoll: 

* Use the ssh address in the home directory of the project to pull/push contents.
* You will need an RSA key pair, where you give Gitlab your public key in order to make this work.

#### Contribution workflow
To have some control on what goes into preCICE, the master branch is only writeable by project members with status master. The contribution workflow for a project member with status developer is given in the following:

* Create an issue describing the feature/bugfix/... to be contributed.
* Create your own branch (from develop) named according to the feature you want to add and ending with "_i#", where # is replaced with the number of the issue just created.
* Implement and test your new feature.
* Merge the latest version of branch develop into your branch.
* Tell Florian or Benjamin to merge your branch into the develop branch.

#### Coding Style
* Main rule: orient yourself on the already written code
* The indentation depth (not including continued statements that exceeded the character line limit) is 2 spaces
* No tabs are used, only spaces (in Eclipse CDT, you can adjust this in the Coding Style)
* CamelCase notation is used, no underlines please!
