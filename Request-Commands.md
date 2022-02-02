# Summary
The application commands `/request list`, `/request new`, and `/request review` are used to submit and manage requests for new data and features to be added into Cerebro. When a user submits a data or feature request, they are automatically subscribed to notifications (in the form of direct messages from Cerebro) when the status of that request is updated by a moderator. Valid requests are approved and added to the backlog while invalid requests are denied. Harmful requests may result in a ban from making future requests.

# Semantics
Cerebro utilizes the following terminology for request commands:
* `data` — Any amount of content — be it official or unofficial — that is stored in the database.
* `feature` — A particular piece of functionality possessed by Cerebro — such as the `/request` command itself!

# Submitting Requests
There is one command that is used to submit new requests:
* `/request new type:[data|feature]`

The `type` flag denotes which kind of request is being submitted. Data requests have a more thorough filtration process but are more likely to be approved. Feature requests are the opposite; they're easier to submit but less likely to be approved. Both request types will walk the user through a series of prompts that require different kinds of input. There are two kinds of input that can be requested.

The first prompt type is a simple yes or no question featuring appropriate buttons to provide a reply. These prompts usually serve to filter requests in some way or establish certain data values preemptively.

![Request Yes/No Prompt](https://i.imgur.com/hOpP0sn.png)

The second kind of prompt is user input. These prompts pose an open-ended question that the user should then respond to with a follow-up message in the same channel in which the prompt was posted. The message will retain any emojis or special formatting that the user includes, though quote markdown using the `> ` syntax will not properly render in some cases.

![Request User Input Prompt](https://i.imgur.com/XRilygU.png)

When a user responds to an input prompt, there will always be a follow-up message confirming what was submitted — rendered in the same way as the contents would be on a request ticket — and the user will then need to make another yes or no choice confirming their input.

![Request User Input Prompt](https://i.imgur.com/DZGsLQI.png)

An affirmative response will navigate the user to the next prompt in the sequence. A negative response will allow the user to re-enter input for the same prompt.

All of the above prompts and sequence stages will feature a "Cancel" button that can be used to terminate the submission of a new request. If at any time the user wishes to cease the process of submitting a new request, this button will halt the process entirely and all previously entered data will be lost.

When a request has been submitted, the user will be presented with a submission notification that bears a request ID for the submission that was just made. This ID can be used to review or delete the request in the future.

![Request Submission Notification](https://i.imgur.com/6XL7A57.png)

Additionally, all moderators will receive a direct message notification regarding the user's submission. This ensures that moderators can review the request in a timely manner without needing to regularly check the backlog.

![Moderator Submission Notification](https://i.imgur.com/YWXh2Cy.png)

After a user has submitted a request, they will be unable to submit another request of the same type until one of two conditions has been met:
* A moderator has approved their request.
* 24 hours have elapsed since their previous submission.

If a user attempts to submit another request of the same type prior to either of those conditions being met, they will receive an appropriate notification in response.

![Request Pending Response](https://i.imgur.com/072A7sF.png)

If a user's request is banished, they will be unable to submit any future requests unless they appeal their banishment to the moderators. If they attempt to submit another request after a previous request has been banished, they will receive an appropriate notification in response.

![Request Banished Response](https://i.imgur.com/spKb245.png)

# Listing Requests
There is one command that is used to list submitted requests:
* `/request list type:[all|data|feature] scope:[all|personal]`

The `type` flag denotes which kind of request should be listed and the `scope` flag denotes whether all requests should be listed or just those submitted by the user invoking the command. When listing requests with the `scope` flag set to `personal`, users will only be able to see their own submitted requests. When listing requests with the `scope` flag set to `all`, users will be able to see their own requests as well as other users' requests — provided that those requests are `Approved` or `In Progress`.

![Request List](https://i.imgur.com/3XjIDVF.png)

# Reviewing Requests
There is one command that is used to review submitted requests:
* `/request review id:[[user input]]`

The `id` flag denotes the ID designation of a given request — as viewed in the submission notification or in the request list. The underlying matching logic is capable of handling partial matches, so not every character in the ID designation _needs_ to be used here, but to avoid matching with multiple requests, users should use as many characters as possible to granularize their input.

Whether a user is a moderator or not will dictate the kinds of interactions available to them when reviewing a request.

## Reviewing Requests as a User
![Review Request — User (Owner)](https://i.imgur.com/v2c4tmR.png)

When a user reviews their own request, they will be presented with the option to delete that request only if it is marked with one of the following statuses:
* `Pending Review`
* `Approved`
* `Complete`

Requests cannot be deleted when they are `In Progress` because the work is already underway for those requests, nor can they be deleted when they are `Denied` or `Banished` for punitive reasons. If a request is marked with one of these ineligible statuses, it will simply not be accompanied by any interactive components. Similarly, when a user reviews a request that they did not submit, they will not have the option to delete it.

![Review Request — User (Not Owner)](https://i.imgur.com/hmAZvW9.png)

## Reviewing Requests as a Moderator
![Review Request — Moderator](https://i.imgur.com/iTOoQ0f.png)

When a moderator reviews a request, they will be presented with a series of buttons that can be used to change the status of that request.
* `Approve` — Marks the request as `Approved`. Does not require confirmation or additional reasoning.
* `Deny` — Marks the request as `Denied`. Requires confirmation and additional reasoning. Can be canceled once initiated.
* `Banish` — Marks the request as `Banished`. Requires confirmation and additional reasoning. Can be canceled once initiated.

Requests that are marked as `Approved` immediately transition to the backlog and become viewable by users with the `/request list` command. Requests that are marked as `Denied` or `Banished` will be neglected from the backlog and remain unviewable by users with the `/request list` command. `Banished` requests carry additional weight in that they prevent the submitting user from making any further requests in the future. This status should be reserved only for requests that are spam or that contain inappropriate, insensitive, or otherwise unsavory content to prevent the submitting users from abusing the request system in the future.

If a moderator chooses to deny or banish a request, they will first receive a confirmation message that will require them to affirm their intention.

![Request Deny Confirmation](https://i.imgur.com/Lv2cloX.png)

Upon affirming their intention, the moderator will then have to provide reasoning for their decision. The reasoning provided will be reflected on the request when the user who submitted it reviews it.

![Request Deny Reasoning Input](https://i.imgur.com/QfORzeA.png)

When a moderator changes the status of a request, they will receive a success notification.

![Status Update Notification — Updating Moderator](https://i.imgur.com/rjV6OQj.png)

Additionally, the user who submitted the request will receive a direct message notification regarding the status update.

![Status Update Notification — User](https://i.imgur.com/QBUg6e0.png)

Finally, all other moderators receive a direct message notification conveying the updating moderator's action. This is for the purposes of accountability and transparency — to maintain checks and balances as well as avoid multiple moderators attempting to moderate the same request at the same time.

![Status Update Notification — Other Moderators](https://i.imgur.com/cYqP7xt.png)