# Contents of the Wiki

- [[The Mission|Home]]
- [[Style Guide|Style Guide]]
- Code Review Process
    - Attitudes
    - The Process
        - When to get Code Reviewed
        - Getting Code Reviewed
        - Reviewing Code
        - Receiving Feedback
- [[Version Control Process|Version Control Process]]

* * *

# Attitudes

- Approach code review with an open mind.
- Feedback should not be given as a judgement of an individual (only code), and feedback should not be received that way either. Don't make it personal, and try not to take it personally.
- Code review is a collective process that relies on the contributions of all members. Try your best to give constructive feedback just as often as you receive it from your peers.
- It is important to remember that it is difficult to strive for ideals, but it is easy to achieve the minimum standard. Be flexible in understanding what is more of a guideline and what needs to be strictly adhered to.
- Not everything matters or makes a practical difference, but it is important to maintain solidarity on what is best practice and should be the agreed upon style. Straying from the agreed styles leads to inconsistency and complacency as a team, and a very slippery slope.

# The Process

Code review is by default asynchronous, but that does not mean conversations are not welcome. Collaboration is highly encouraged, as long as it is possible to find a mutually agreeable time to do so. If a thread starts to become a rather long back-and-forth, or the issue at hand is particularly difficult to express in text, it may be time to have a live conversation.

### *When to get Code Reviewed*

- Code should be reviewed before it gets deployed- the earlier that it gets reviewed, the better. However, code in progress is not only hard to review, it may not be a very effective way to use a peer's time and attention.
- Generally, after a feature has been completed, its unit tests sufficiently created and finished, and having been tested by the owner, then would be a good time to consider submitting code into the process.
- Assuming a regular workload, finished features and groups of commits should be sent for review daily.

### *Getting Code Reviewed*

- Commit atomically, and commit often.
    - Aim to be able to revert individual features based on commits alone. If several unrelated features at once would be affected by removing a single commit, it may be a sign to break up the changes into several revisions instead.
    - If a run of several commits hasn’t been pushed yet, consider whether any rebasing is necessary to clean up the change history.
- A well-formatted consists of a short title and an in-depth body, if needed.
    - *Commit title*: The title should be a short feature-centric description of the contents of the commit. Try to limit this to 80 characters in length.
    - *Commit body*: The body should include detail and context that cannot be fit within the title, and also any information that can tie the commit to any Task software (Asana, JIRA, etc.). When fixing bugs, it would be good to have what factors caused the bug be to revealed, or what decisions were made to determine that a change needed to occur. Any task identifiers should be last line, formatted consistently in a way that can identify what system it came from and what it relates to (e.g. ASANA-TASK=[TASK NAME], JIRA-ID=[XYZ-123]). Try to include a newline character every 80 characters in the body as well.
```
    // good commit content
    Fix to populate fields on Insert when created from external system.

    It was discovered that Custom_Object__c was not getting fields associated
    since the splines were not being reticulated when the moon is blue.
    ASANA-ID=[Client Project - Task Name for Fix]

    // a less good commit title/body
    bug fixes
```
- Create a Pull Request for the commits that need to be reviewed. Mention at least one QA Engineer, and additionally any other individuals that are to be the reviewers in the top-level comments on the Pull Request.

### *Reviewing Code*

- Leave comments as close as possible to the source of the issue(s) to be fixed.
- Feel free to suggest improvements, but avoid providing code to be used directly. Unless asked for an example, giving ad-hoc code limits understanding for the owner of the code and may stifle conversation and growth. When necessary, leave pseudo-code to illustrate a point or to provide guidance.
- After rounds of changes are communicated and fixed, leave a final comment on the thread saying `Looks good` or equivalent to denote that the Pull Request has been reviewed and accepted. This is done to leave a comment trail of whether the review took place.
- Make sure to also select the `Approve` button at the top of the Pull Request details to indicate to the author that it's okay to merge.

### *Receiving Feedback*

- Make sure to reply to each comment as to what the result will be (Fixed, Won’t Fix [explain why], or discuss, etc.). Otherwise, the assumption for every comment without a reply is that it is still __open__ and __unresolved__. Since the Activity Feed serves as a history of the review, it is better to be more explicit with what is decided.
- In order to accept a change to implement, consider creating a Task directly under the comment. This will show that the comment was accepted, and having to enter a task title will validate that the issue was understood.
- When making changes, it is important to look in the Pull Request’s Activity feed to make sure that there is a reply for each comment, since further changes to the Pull Request may Outdate some comments and remove them from being immediately visible in the details of the Request.
- Feel free to discuss suggestions for improvement further if there are sufficient reasons not to implement feedback given. However, try not to be defensive about your code, as we are all seeking to improve code quality together.
- After getting an `Approve` for the Pull Request, merge it into the intended upstream branch.