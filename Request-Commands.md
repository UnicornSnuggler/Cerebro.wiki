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

The `type` flag denotes which kind of request should be listed and the `scope` flag denotes whether all requests should be listed or just those submitted by the user invoking the command.