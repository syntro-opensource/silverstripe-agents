# Working on Silverstripe Agents
## Pick up an issue
Read the assigned GitHub issue and its linked roadmap (#2). Use the issue’s outcome and acceptance criteria to define the scope. Check that each “Blocked by” prerequisite is available on the target branch. If one is missing, identify the dependency and explain which acceptance criteria it blocks.

Start from the current target branch and create a branch for the issue. Keep the change focused on one reviewable outcome. Follow the conventions in the existing code, Composer configuration and CI workflows.
## Verify the change
Exercise the feature through the entry point named in the issue. Run the relevant project checks and tests. Use deterministic provider fixtures for automated inference tests. For a CMS change, give the reviewer a short sequence they can repeat in a CMS installation and the result they should see.
## Hand off the work
Open a draft pull request. Describe the outcome, list the commands you actually ran and their results, and identify any acceptance criteria still outstanding.

- AFK — Work independently once the prerequisites are met. For a completed implementation, put Closes #<issue-number> in the PR description.
- HITL — Deliver the experiment or implementation up to the decision or acceptance step named in the issue. Include reproducible evidence, your recommendation and the specific question for the maintainer. Use Refs #<issue-number> while the decision is pending. Leave the issue open until the maintainer records the decision.

The maintainer reviews and merges the PR.
