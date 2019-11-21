How to squash your commits from the terminal before merging:

    Make sure your branch is up to date with the current `develop` branch.
    Run `git rebase -i develop`.
    You should see a list of commits, each commit starting with the word "pick".
    Make sure the first commit says "pick" and change the rest from "pick" to "squash". -- This will squash each commit into the previous commit, and continues until every commit is squashed into the first commit.
    Save and close the editor twice (It will give you the opportunity to change the commit message).
    Finally, force push the final, squashed commit with `git push --force-with-lease origin`.

Squashing commits can be a tricky process but once you figure it out, it's really helpful and keeps the repo concise and clean.

