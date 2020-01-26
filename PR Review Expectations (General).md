
# PR Review Expectations

## Entry conditions:
I consider the following to be base-level due diligence on the part of the PR owner. Noncompliance with any of the following might be a contributing reason to reject a PR.

### Code compiles
1. ideal would be from command line
    1. Windows: git-bash or DOS/Power shell
    1. Linux: terminal window
1. if not from command line, then clear instructions how.
    1. most of us are using eclipse. since everyone's familiar with this, the big question is, which build target ("configuration" in eclipse parlance) should be built.
1. if PC-based build (e.g., UT) is not possible, specify in PR preamble how to generate a build
example: for GHS projects, specify the .gpj file to use


### Code compiles clean
1. this means, NO WARNINGS
1. highest possible warning level (ala MSVC), or else, all possible warnings enabled (GCC). if the highest level is not already enabled, I may enable it locally and rebuild.
    1. _In my own personal opinion, we should enable the compiler option that treats warnings as errors._
1. advise in the PR preamble which compiler warnings are addressed by the story and PR, which remain (with Jira issue(s) that address(es) them).


### All enabled UT cases pass
1. if different build targets enable different mixes of UT test cases, advise which are in scope for "this" PR
1. if the PR doesn't address existing failures, advise this in the PR preamble, along with the Jira issue(s) that address(es) them.


### Complexity metrics are under Ford limits
1. Cyclomatic Complexity: 15 for hand code
1. Static Paths Count: 300 for hand code.
1. NOTE: if we own the code generator, then we have the ability to make the output comply. The relaxed limits from the eSOW package for generated code, apply only to generated code where we cannot control the code generator.


### Code coverage is 100% in the functions covered by the PR
1. normally, this means coverage for the file is 100% (required by ECU Software Testing Requirement Test: 3.1-1)
1. if the PR does not address existing incomplete coverage, advise in the PR preamble, along with the Jira issue(s) that address(es) what it will take to get to 100% coverage.
1. for functions whose complexity metrics exceed Ford limits, I expect 100% decision coverage
1. if coverage build options are not enabled (e.g., GCOV in GCC), I reserve the right to enable at a project level and rebuild, then commit the new project files on top of what's there.


### Static analysis builds clean
1. this means, the log file has no warnings or errors. Be sure to check the log file! I do!
1. the code under review has no MISRA or TS-17961 violations
    1. Polyspace Bug Finder and Code Prover call it "ISO 17961" (instead of "TS-17961")
1. if you have a developer-focused PSBF project, that is what I will use. if not, provide instructions in the PR preamble.
    1. be sure to update the analysis tool project (e.g., PSBF command-line settings) along with your UT project!
    1. _**Note**_: The analysis tool must "examine" the code with exactly the same build options as are used in the UT project.
1. MISRA 2012
    1. **be sure to include all rules from Amendment 1.**
    1. all "required" and "mandatory" rules and directives must be enabled. no possibility of exemption.
    1. for "advisory" rules and directives, exemptions may be granted on a per-instance basis. normally, no project-wide exemptions.
    1. if using PSBF, the justification comments inserted into the code must be approved by the review board (i.e., PR reviewers)
1. we expect _**all**_ code to comply, though it will be easier to get an exemption granted for test case code, and stubs and mocks, than it will be for the code being tested.
1. for all exemptions, a justification must be filed in an markdown-format document, using the template found in the MISRA 2012 specification. the intent would be that these justifications will become part of the generated Doxygen output.
    1. The same justification format should be used for TS-17961 exceptions.


### Doxygen project builds clean and generated output looks good
1. be sure to update the Doxygen project (*.doxyfile), the same as you do your UT project. with one exception, Doxy also needs the same command-line build options as does the UT project.
    1. if any MISRA or Functional Safety exemptions have been requested, ensure the justification is included in the Doxy project.
1. be sure to check the log file. should be clean, meaning, no entries!
1. actually *look* at the generated output. if it doesn't look like you want, tweak until it does.


## All changes have proper traces
1. MISRA Required Dir 3.1 mandates that all code shall be traced to requirements; neither QA/C nor Polyspace have a good way to confirm this, leaving confirmation to code reviews.
1. The method recommended in the MISRA spec is to trace from code to design, which should trace to requirements and be subject to approval by revision control board.
1. Requirement for now: use Doxy `\req{requirement_id}` macro in a function header to point to the requirement. Per previous prerequisite, be sure to confirm Doxy output actually works and there are no warnings in the log file related to this.


## Further expectations
### Story Updates
The 1st thing I do after checking the Entry Conditions is to look at the story, to give me the context for the PR. I really expect the developer to update the story, describing the things he or she had to do to accomplish the task.
- documentation created (beyond Doxy comments)
- unexpected problems that influenced design or implementation
- alternative approaches considered, with reasoning for rejection
- in-process alterations to direction taken (e.g., oral conversation that gives new insight or alternative idea)

If the developer has not updated the story, then the ability to do a quality review is significantly hindered.

### Optional: target UT project
1. If supplied, same rules apply as for UT build
1. reason for doing this: preview of what the supplier may see when they integrate the component. different compilers look at code differently, and what may be good on the UT system, may not work at all on target.
1. if possible, enable MISRA and/or Functional Safety warnings or analysis. If GHS is used, this is expected.
    1. note: some tools (e.g., GHS) do not support MISRA 2012. If this is true, the only requirement is that the 2004 rules are enabled that correlate to 2012 rules. I can provide a table that correlates MISRA 2012 to MISRA 2004.


## Checklist
- [ ] story in Review state
- [ ] story has problem statement, such that interested parties can figure out what is being requested
- [ ] story has update from developer describing problems overcome, alternate choices & why not taken, in-process changes to design, expectations, acceptance criteria, new or changed requirements, etc.
- [ ] story has commit comments that talk about work done
- [ ] if story has Acceptance Criteria, either story or PR Review must instruct reviewers how to confirm for themselves that each criterion has been met.
- [ ] code traces to design documentation (preferred) or and/or requirements
- [ ] design documentation traces to requirements
due diligence artifacts attached to PR review (preferred), story, or other controlled location such that the history will "ride along" with the delivery product for whatever is the document-retention policy related to active projects.
- [ ] due diligence: metrics: demonstration that branch code improves over the development branch. this does not 100% of the time mean that all metrics must be better than what is found in dev, but if any metric is worse, the story must explain why 
- [ ] due diligence: build has no warnings with highest warning level set
- [ ] due diligence: all unit tests pass
- [ ] due diligence: code coverage achieves 100% line coverage. if not achieved, unit test cases need to be updated
- [ ] due diligence: highest cyclomatic complexity rating is 15. for all functions with a higher rating, code coverage is expected to achieve 100% decision coverage
- [ ] due diligence: highest static paths count is 300. for all functions with a higher rating, code coverage is expected to achieve 100% decision coverage
- [ ] changed code references requirement-driven reason for change. prefer Doxy comments, but expect at least a normal comment.

