##Work Flow

Some of things may looks kiddish but thats a part of learning :) Feel free to cross question why, cause thats very important for me and you and for the whole company.

Ground Rules: No exceptions ;)

* The day you have joined the team. Every piece of code is your code. No code belongs to any individuals. So don't say thats its his code or her code.
* We are not shipping some specific developer machine. So please don't answer thats its working on my machine or some other developer machine. It should just work on everyone machine :)
* Hunt for the person if you have do.

Here comes the workflow :). This is just an experience. Come back with more feedback please :)

* Any task taken should always be done in a separate branch usually checked out from master.
* Make sure once you start working on it. You create a pull request and add labels to it. Refer [Pull Request](#pull-request) for more details
* Make sure you create a basecamp todo list.
* One todo list == One github Pull request
* Specific todo on github pull request as comment and in basecamp todo list description specify pull request.
* Code should be merged from master branch at regular intervals of time to avoid conflicts at later time.
* Make sure you have made a change log listing all the changes in the unreleased_changes folder. The name of the file should be the name of the branch you are working on. The format of the file should be picked up from sample_example.md in the same folder. There is a githook to automatically create when you checkout.
* Pull request will be merged from github. Don't merge from terminal to master. 
* Every pull requests will be reviewed by fellow developer and label will be added or removed like tobereviewed, reviewfailed, reviewpending
* Please write a detailed wiki for everything. 
* There is a format for model. Here you can see something.

        # Model Constants
        # External Modules
        # Internal app Modules
        # Third party gem configurations

        # attr_accessible
        # attr_accessor

        # Has one relationships
        # Belongs to relationships
        # has_many relationships
        # Has many thrugh relationships
        # habtm relationships

        # validations

        # default scopes
        # custom scopes

        # callsbacks as per the order they happen
        # before_validate
        # before_create
        # after_create

* Once the code is deployed on a staging server and tested thoroughly all the errors of the server on airbrakeshould be marked as resolved before submitting a pull request to be merged in master.
* Please don't just write code. Understand whether its working fine or not. Take access for new relic. Keep an eye there whats happening. Is there any piece of code which is killing the performance
* We are way way behind in test coverage. I can say we don't have any test coverage actually. So please put some effort and write some test cases.
* Please write detailed notes in unreleased_changes. Don't do it for formality.
* Please do not write very lengthy lines of code, they become difficult to read. 80 characters is a pretty standard limit for the length of a line, please ensure that each line in your code is around that mark. You can configure your editor to show a vertical line to help your achieve the same. If line is longer than that, break it up into smaller logical fragments

      In Sublime you can set marker using this in your user setting.

      "rulers": [80, 120],

###Switching from a task

* If you are working on something and that was put on hold in between state. Then pull request should be mark a label with toBeTested, onHold etc

* Always write migrations as per the standards and specific migrations should be handled in unreleased changes notes. The developer who is deploying code is responsible to handle it.


###Generating Migrations or rake task for modifications in the database or altering some data.

You can generate a data migration as you would a schema migration:

    rails g data_migration add_this_to_that

By default, the migration also generates a schema migration by the same name. This allows you to do things like:

    rails g data_migration add_this_to_that this:string

If you need a data only migration, either run it as such, with the skip-schema-migration flag:

    rails g data_migration add_this_to_that --skip-schema-migration

If you are running a big massive data migrations. Create a task for it instead of creating a data migrations

### Issue management

* Please don’t create filters for airbrake issues in your inbox. If you are creating one then make sure if you are creating one you keep an eye on it regularly.
* Create github issue for the same airbrake
* Assign the bug to respective person who can fix it faster. Assign labels.
* Get it fixed in 48 hours. 72 hours should be the deadline.

#### Creating an issue on Github

* On GitHub, navigate to the repository for which you'd like to create issue.
* On the right sidebar click on "Issues" and then click on "New Issues"
* Issues can be resolved as marked using git commits itself.

#### Github support a number of synonyms:
* fixes #xxx
* fixed #xxx
* fix #xxx
* closes #xxx
* close #xxx
* closed #xxx
* For details click [here](https://github.com/blog/831-issues-2-0-the-next-generation)

### Pull Request

Create a pull request to propose and collaborate on changes to a repository. These changes are proposed in a branch, which ensures that the master branch is kept clean and tidy. Before you can open a pull request, you must create a branch and then add commits to the branch. Pull requests can only be opened if there are differences between your branch and the upstream branch.

* On GitHub, navigate to the repository to which you'd like to propose changes.
* Branch dropdown menuIn the "Branch" menu, choose the branch that contains your commits.
* To the left of the "Branch" menu, click the green Compare and Review button.
* The Compare page will automatically select the base and compare branches; to change these, click Edit.
* On the Compare page, click Create pull request.
* Type a title and description for your pull request.
* Click Create pull request.
* Any issue generated on airbrake shuld also be created on github and its lifecyscle should be tracked on github.
* Important labels are inprogress, developmentdone, tobereviewed, reviewfailed, reviewdone, testingdone, readyforproduction. They should be marked properly. 

Whenever we work on a branch and once its ready. We need to generate a pull request for it. One option is going to browser and create a pull request for the respective branch. Other way is via terminal.


1. Open on your .bashrc or .zshrc and paste the following code.


        function pr () {
          local repo=`git remote -v | grep -m 1 "(push)" | sed -e "s/.*github.com[:/]\(.*\)\.git.*/\1/"`
          local branch=`git name-rev --name-only HEAD`
          echo "... creating pull request for branch \"$branch\" in \"$repo\""
          open https://github.com/$repo/pull/new/$branch
        }

        export -f pr


2. Once pasted. Reload your .zshrc or .bashrc via


        source ~/.zshrc or source ~/.bashrc


or open a new terminal window.

3. Go the the project and switch to the branch for which you want to create a pull request. Type

        pr

## Guidelines to deployer

* Deployment should be done after 9pm IST.
* Deployer is responsible for copying all the code from master branch to release branch. No one will merge into release branch
* Deployer will copy all the content form unreleased chanegs. Organise it as many branch files can be there.
* He is responsible for updating change log. Please specify version, date time and name of the deployer in change log.
* Update release notes on github
* Send email notifications to the group. There is a email thread going on. Please notify everyone that code has been deployed.
* Use proper tag for release. Format is: release-version. Please keep it consistent like release-26.10
* Don't just increment the counters. Understand whats going out in release notes and then increment the value

Happy Hacking :)
