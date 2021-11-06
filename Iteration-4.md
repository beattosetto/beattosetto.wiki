## Goal
- Fix bugs that found in [[Iteration 3]]
- Fix text overflow in collection card
- Improve code coverage performance
- Change icon of slider & spin in beatmap infobox
- Add website icon & website information on website header
- Fix test that cannot run on GitHub action
- Add live render beatmap card on add beatmap page
- Add update beatmap metadata system
- Add comment section on collection page
- Add profile page
- Add beatmap approval page
- Add licensing on README.md
- Fix bug that is regress from pull request in [[Iteration 4]]

## Features
- Collection Page
  - Comment section
- Profile Page
- Add beatmap page
  - Live render beatmap

## Acceptance Criteria
- Users can access profile page.
- Users can comment on each beatmap collection.
- Code coverage have improved.
- Have licensing in README.md.

## Retrospective

**What have we done?**
- We complete all features in this iteration.
- Complete licensing issue.
- Improve icons in information.
- Add meta tags for SEO.
- Fix overflow bug.
- Complete comment section.
- Make Action system (Beatmap information update system).
- Fix color in action base on mockup.
- Complete profile page (collection listing).
- Complete beatmap approval system.
- Complete beatmap management system (deletion only).
- Complete live render beatmap card. User can view beatmap before adding.
- Transfer osu! profile to `Profile` model when user login with osu! OAuth first time.
- Fix fallback value bug. This changes make deleting user possible.
- Fix logging bug occurred in PostgreSQL.
- Add more tests

**What needs improvement?**
- Test before adding features.

[[Home]]