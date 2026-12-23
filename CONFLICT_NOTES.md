# Merge Conflict Notes

## Where the Conflict Happened
A merge conflict occurred in `README.md` on line 2 (`Project status:`).

## Cause
- On `main`, line 2 was changed to: `Project status: Main branch updated with repo setup.`
- On `proposal`, line 2 was changed to: `Project status: Proposal ready for review on proposal branch.`

## Resolution
After running `git merge main` on the `proposal` branch, I manually removed the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) in `README.md` and combined both lines into:
`Project status: Repository setup complete and proposal ready for review.`
