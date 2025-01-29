# Branching
## New Features
1. Work from development branch
2. Create a new branch for the new feature
3. Use a descriptive branch name
4. Merge feature branch into development branch
5. Merge often - the features per branch should be very small, ideally merge everyday

## Main Branch
1. Merge development branch at agreed intervals
2. Total test suit and code checks must be run and passed
3. Sign off for the pull request must include the test team leader

## Hot Fix
1. Branch off of main
2. Pull request must be signed off by a supervising team member
3. Merge into main after test and code checks are passed
4. Merge hot fix into development branch and other feature branches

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
       

```

# Pull Request Templates
Copy and paste below markdown into pull request, then fill out required information.  

## Fix 
```
## Describe your changes

## Issue ticket number and link

## Checklist before requesting a review
- [ ] I have performed a self-review of my code
- [ ] Tests available? 
- [ ] Any unintended results? (if so, documented? Other fixes in progress? Tickets created?)
```

## Feature 
```
## Describe the feature

## Kanban ticket number and link

## Checklist before requesting a review
- [ ] I have performed a self-review of my code
- [ ] Tests available? 
- [ ] Verify meets function requirements?
```

## Other 
```
## Describe changes

## Issue ticket number and link

## Feature/Documentation

## Checklist before requesting a review
- [ ] I have performed a self-review of my code
- [ ] Tests available? Required?
- [ ] Infrastructure updates required? 
```

 