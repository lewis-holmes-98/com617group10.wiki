## Coding Standard
Due to the fact there are many developers working on one project, our code could look very different if we don't implement a standard for elements of the code such as class naming conventions and variable naming conventions.

We are going to implement the Google conventions in our code. We decided upon the Google style guide was due to the ease of which each standard could be understood. You can see below a simplified wording of this naming convention which the team have agreed to follow.

| Type        | Rule      | Examples    |
| ----------- | ----------- | ----------- |
| Method Names        | Method names are written in lowerCamelCase.        | `sendMessage` or `stop`      |
| Method Names        | Method names are typically verbs or verb phrases.       | |
| Constant Names        | Constant names use CONSTANT_CASE: all uppercase letters, with each word separated from the next by a single underscore        | `NAMES` or   `EMPTY_ARRAY`   |
| Constants        | Constants are static final fields whose contents are deeply immutable (unchanging) and whose methods have no detectable side effects.        |  |
| Non-constant field names        | Non-constant field names (static or otherwise) are written in lowerCamelCase.        | `computedValues` or  `index`|
| Non-constant field names        | These names are typically nouns or noun phrases.        | |
| Parameter names        | Parameter names are written in lowerCamelCase.        | `loader` or  `minNumber`|
| Parameter names        |One-character parameter names in public methods should be avoided.       | not `x` or `a`  |
| Local variable names        | Local variable names are written in lowerCamelCase.        | `message` or `totalAmount`  |

The full version is available [here]: https://google.github.io/styleguide/jsguide.html
## Git Strategy

The purpose of a Git strategy is to make all Developers aware of the process that code changes should go through before they are committed to the `master` branch. When using a well-defined Git Strategy, no code should be able to enter the `master` branch without first passing all tests and in some cases be manually reviewed. The purpose of the strategy is to ensure broken code is not in the master branch.  

One of the first Git Strategies to be adopted by the Developer Community was Vincent Driessen's "Git Flow" which was described in "[A successful Git branching model][successful-git]". Out of familiarity, the team would have used this strategy, however a recent addition to the blog post in March 2020 (10 years after it's original release) suggests that GitFlow is not the best solution for applications that don't need to be "explicitly versioned". He also specifically points out "Web Apps" as "not the class of software that I had in mind when I wrote the blog post" and instead suggests a "much simpler workflow".  

The workflow that he suggests as an alternative is "[Github Flow][github-flow]" which is a much simpler workflow to follow. [GitHub Flow][github-flow] suggests that the `master` branch should always be deployable meaning it always builds and all tests pass. The strategy also suggests that branches should be branched off of master for any feature or fix. This is the point at which we would need to adapt the GitHub Flow branching model to meet our needs better. We instead would need a branch called Dev the is branched off of master which all our feature/fix branches branch from. This is due to the fact that the way we are splitting up development between our team means that 1 developer's code might be dependent on the code of another developer. In an ideal situation, each developer would work on a stand-alone piece of the project. This may work in the future once the core of the project is built however, to begin with, there will be dependencies between developers. In order to resolve this our dev branch will be the equivalent to the master branch in "GitHub Flow" without the requirement that the "branch is always deployable".  

If this project was to be a Production application, then we would use the dev branch for the initial development of the application however, once the initial application was built, we would then use true [Github Flow][github-flow] for any future features or fixes.  

### Branching, Pull Requests and Approvals

Our adapted GitHub Strategy workflow for features/fixes can be seen below:
1. **Create a Branch** - Use a descriptive name for the branch - it should describe what the fix/feature does
2. **Add Commits** - Work on your code in the branch - making sure to use descriptive commit messages
3. **Open a Pull Request** - Make sure to describe the solution provided by the branch in the Pull Request description
4. **Discuss and review your code** - For a branch to be committed we have decided that at least 1 other developer in the team has to review the code changes before merging and all automated tests will have to pass.
5. **Deploy** - We also have decided that 1 developer should be able to successfully build the code, run all tests successfully as well as test the feature/bug fix that has been implemented.
6. **Merge** - Once steps 4 & 5 have been complete, the code is ready to be merged into dev. Once merged, the original issue (if created) can now also be closed.


### CI/CD Pipeline

In order to assist with the testing of new code an automated workflow has been setup using GitHub Actions in order to automatically build the code using Heroku. Unit and integration tests must be included whenever new functionality is implemented and wherever applicable.  

In a 2016 paper named "[Usage, Costs, and Benefits of Continuous Integration in Open-Source Projects][ci-usage]" where over 34,500 open source repositories and over 1,500,000 automated builds were studied, it was found that, within Open Source Projects, when a CI pipeline is used the rate of releases was "double the release rate" of a project not using CI pipelines. However, it was also found that projects with CI pipelines are 5% less likely to accept pull requests. The explanation given in the paper is due to the fact that with CI all pull requests provide build information, meaning code that doesn't pass all tests won't be merged; whereas in a project with no CI it is more likely for code that doesn't pass tests to still be merged. The paper also concludes that pull requests on projects that use CI are usually merged over 25% faster than those without CI pipelines.

From this paper, we can conclude that by using a CI pipeline in our code we can expect:
- A greater release rater of features and fixes
- Quicker identification of bugs
- Faster time for code to get from feature/fix branches to our shared codebase


## Agile Methodology

In order to gain these benefits within our development process we have decided to implement a simplified version of a "full-time" Agile framework. The reason we have not implemented a full framework is due to the fact that we are working only a small part of our work week on this project meaning that we want to be able to maximise the development time spent on the project. If we tried to implement a full framework then the majority of our time spent on the project would be working on the Agile process rather than the actual work.  

In order to get the best balance between our framework and our development we have decided to adapt a version of [Scrum][agile-scrum]. As described by Atlassian, there are 6 events that take part in a scrum cycle. However, we are able to condense these into the following 4 stages:

- Sprint Planning
- Daily Scrum
- Sprint Review
- Sprint Retrospective

In order to meet each of these 4 stages we have setup the following:

- Weekly Sprint meetings where we can have our planning, review and sprint retrospective.
- A Jira board to keep track of our backlog and work to-do
- Teams channel for daily updates

Usually in a Scrum you review the work that has been done at the end of every sprint as part of the "Sprint Review", however for us the review of pull requests counts as our sprint review. This is due to the fact that most pull requests should be ready to close at the end of each sprint anyway. During these pull request review we'll check the code of other developers together to check for standard adherence, code quality as well as the fact that the feature or fix does as it was intended to.

### Task Tracking

In order to keep track of milestones and deadlines we have leveraged the "Project" tool that is provided by Jira. It provides a Kanban style board for use in your project in order to keep track of tasks and task states. For our project we have the following columns:
- Backlog - All tasks start in the backlog, this is our "to-do" list of all tasks that have not yet been started.
- In Progress - These are tasks that have been assigned for the sprint that week.
- Pending Review - These are tasks that the developer has completed but need to be reviewed by another member of the team.
- Done - These are tasks that have been both completed by the developer as well as reviewed by another team member

Each week during our planning meeting we will update the state of all tasks, add any additional tasks to the backlog and then assign tasks for the next sprint.

Due to the fact that we have a short timeline for this project our task board is really important in visualising how much work is left to complete as well as the progress of work during a week. It will allow us to see our "burndown rate" - how much work we are going through per week and will also allow us to speed up development if we are falling behind our deadline.

[successful-git]: https://nvie.com/posts/a-successful-git-branching-model/ "GitFlow"
[github-flow]: https://guides.github.com/introduction/flow/ "GitHub Flow"
[ci-usage]: http://cope.eecs.oregonstate.edu/papers/OpenSourceCIUsage.pdf "Open Source CI Usage"
[agile-advantages]: https://cs.anu.edu.au/courses/comp3120/public_docs/WP_PM_AdvantagesofAgile.pdf "Advantages of Agile"
[agile-scrum]: https://www.atlassian.com/agile/scrum "Scrum"