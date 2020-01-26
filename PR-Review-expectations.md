### PR Explanation
* Identify the story involved (provide a link!)
* Identify whether this is a formal or informal review
  * If formal:
    * intent is to seek approval and then merge into `bancc-dev`
    * Artifacts for ALL appropriate due diligence is attached to PR in some manner.
  * If informal, then only opinion is sought, branch should never be merged into anything.
* Purpose of PR: briefly explain what is the main point of the PR. If appropriate, PR author should provide commentary on changed files (in the Files Changed tab).

**Note**: If a formal review is identified, then the expectation is that the PR author will not waste the time of the reviewers. All files changed should be thoroughly checked (e.g., static analysis, code coverage, etc.) and ready to merge immediately, with no follow-up actions required.


### The following items comprise items the developer should double check before creating most PRs
- [ ] Story is in Review state (if Formal Review is checked);
- [ ] Story's Description field includes a problem statement, such that interested parties can figure out what is being requested;
- [ ] Story has updates from the developer(s) describing problems overcome; alternate choices & why not taken; in-process changes to design, expectations, acceptance criteria, new or changed requirements; etc.
- [ ] Story has commit comments that talk about work done (not just "fixed bug" or "changed files");
- [ ] If the story has Acceptance Criteria, either the story or the PR Review must instruct reviewers how to confirm for themselves that each criterion has been met;
- [ ] Code traces to design documentation (preferred) and/or requirements;
- [ ] Design documentation traces to requirements;
- [ ] Due diligence artifacts have _detail showing that upon approval, the PR code will improve the development branch_; if not available on CI system, then should be attached to PR review (preferred), story, or other controlled location such that the history will "ride along" with the delivery product for whatever is the document-retention policy related to active projects;
- [ ] Due diligence: **metrics**: demonstration that branch code improves over the development branch. this does not 100% of the time mean that all metrics must be better than what is found in dev, but if any metric is worse, the story must explain why;
- [ ] Due diligence: **build log** demonstrates there are no warnings with highest warning level set
- [ ] Due diligence: **unit test log(s)** show that all tests pass
- [ ] Due diligence: **gcov log** shows that code coverage achieves 100% line coverage. if not achieved, unit test cases need to be updated;
- [ ] Due diligence: highest cyclomatic complexity rating is 15. For all functions with a higher rating, code coverage should achieve 100% decision coverage. **Developer is expected to list each of these complex functions with its decision coverage value.**
- [ ] Due diligence: highest static paths count is 300. For all functions with a higher rating, code coverage should achieve 100% decision coverage. **Developer is expected to list each of these complex functions with its decision coverage value.**
