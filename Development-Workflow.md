# Issues
For every new feature, bug etc., one issue should be created.
This issue should be referred to in the pull requests related to the issue.

Every issue should have labels of three types: its area(s) (such as area:frontend-android), its current status (initially, status:new unless you immediately start working on it) and its type (such as type:bug).

Every issue must have an owner.
The one who is assigned to an issue owns it, and is responsible for working on it or assigning it to someone else.
If assigning an issue to someone else, communicate this to them (by either @mentioning them, sending them an email or pinging them in Slack).
Issues also serve as documentation for all the work done related on this issue.
For a feature request, this means that any related documents such as design docs should be linked here.

# Pull Requests
All code is contributed to the repository through pull requests.
When creating a pull request, it is good practice to first ensure your changes merge cleanly with the current master (i.e. you should rebase your changes before submitting a pull request).
We do not use merge commits, only rebases!

All pull requests undergo code review.
When your pull request has been approved by your reviewers and passes CI tests, you may submit it.

# Commit Messages
Commit messages should be brief but informative.
They should describe what the change is.
Additional context and motivation behind the change should be part of the pull request and tracking issue.