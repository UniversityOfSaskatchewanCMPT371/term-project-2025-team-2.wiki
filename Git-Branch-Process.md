# Branching

## Branch Naming
- Use consistent and descriptive branch names.
  ```bash
  feature/user-authentication
  bugfix/fix-null-pointer
  ```

## Commit Messages
- Use clear, concise commit messages.
- Follow the format: `type: description`.
  - Types can include `feat`, `fix`, `docs`, `chore`, etc.
  ```bash
  feat: add new feature for user authentication
  fix: resolve issue with null pointer exception
  ```

## New Feature Branch
1. Work from development branch
2. Create a new branch for the new feature
3. Use a descriptive branch name
4. Merge feature branch into development branch
5. Merge often - the features per branch should be very small, ideally merge everyday

## Main Branch
1. Merge development branch at agreed intervals
2. Total test suit and code checks must be run and passed
3. Sign off for the pull request must include the test team leader

## Hot Fix Branch
1. Branch off of main
2. Pull request must be signed off by a supervising team member
3. Merge into main after test and code checks are passed
4. Merge hot fix into development branch and other feature branches

***

```mermaid
  gitGraph
       commit id: "M1"
       commit id: "M2"
       branch develop
       branch feature_1
       commit id: "F1"
       checkout develop
       branch feature_2
       commit id: "F2"
       checkout main
       branch hot_fix
       commit id: "Hot_1"
       checkout main
       merge hot_fix
       checkout develop
       merge feature_2
       merge feature_1
       checkout main
       merge develop
       commit id: "M3"
       commit id: "M4"
       checkout develop
       commit id: "D"
       

```

***

# Pull Request Templates
Copy and paste below markdown into pull request, then fill out required information.  

## Fix 
```
## Issue
Describe issue

## Fix
What was done to fix the issue, any outstanding work

## Checklist before requesting a review
- [ ] I have performed a self-review of my code
- [ ] Tests available? 
- [ ] Any unintended results? (if so, documented? Other fixes in progress? Tickets created?)

Issue ticket number and link
Use keyword (fixes, closes, etc) #(ticket number)
```

## New Feature / Functionality 
```
## Feature
Describe the feature added

## Testing
Describe testing completed, tests written or why not

## Checklist before requesting a review
- [ ] I have performed a self-review of my code
- [ ] Tests available? 
- [ ] Verify meets function requirements?

Kanban ticket number and link
Use keyword (fixes, closes, etc) #(ticket number)
```

## Testing / Refactor
```
## Improvement
Describe improvement made, tests added, code refactored

## Testing
Describe what testing was done, or is being added 

## Checklist before requesting a review
- [ ] I have performed a self-review of my code
- [ ] Tests available? Required?
- [ ] Infrastructure updates required? 
- [ ] Is this after code freeze? (No new functionality added)

Issue ticket number and link
Use keyword (fixes, closes, etc) #(ticket number)
```

## Other 
```
## Describe changes

## Feature/Documentation

## Checklist before requesting a review
- [ ] I have performed a self-review of my code
- [ ] Tests available? Required?
- [ ] Infrastructure updates required? 

Issue ticket number and link
Use keyword (fixes, closes, etc) #(ticket number)
```

# Pull Request Review Template

```
## Checklist before approval
- [ ] Reviewed code for style
- [ ] Basic check of correctness (does it appear like it will do function as intended)
- [ ] Tests available? Required? Run? Passed?
- [ ] Infrastructure updates required? (ticket created for updates if needed)

## Corrections
Any changes required?
Issues in code?
Pull request missing information?
Further testing needed?

## Comments
Any additional comments about request

```
 