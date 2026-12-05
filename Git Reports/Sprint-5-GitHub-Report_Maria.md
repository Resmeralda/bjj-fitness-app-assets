
# Sprint 5 GitHub Report - Maria

## Repository

**Repository:** BJJ-ios-mobile  
**Repository URL:** [https://github.com/Resmeralda/bbj-ios-mobile](https://github.com/Resmeralda/bbj-ios-mobile)

## Pull Requests

### PR 1

**Title:** BJJ-111: Test and Fix Application Issues  
**PR Link:** [https://github.com/Resmeralda/bbj-ios-mobile/pull/16](https://github.com/Resmeralda/bbj-ios-mobile/pull/16)  
**Author:** Maria  
**Reviewers:** Nick (Approved)  
**Merge Date:** December 3, 2026  

**Individual Contribution:** Removed duplicate Flutter configuration and source files, resolved dependency and import issues, consolidated Recovery screens, fixed application startup and login layout issues, and expanded automated testing and CI coverage reporting.

### PR 2

**Title:** BJJ-114: Replace placeholder data and complete Recovery and Nutrition  
**PR Link:** [https://github.com/Resmeralda/bbj-ios-mobile/pull/17](https://github.com/Resmeralda/bbj-ios-mobile/pull/17)  
**Author:** Maria  
**Reviewers:** Nick (Approved)  
**Merge Date:** December 3, 2026  

**Individual Contribution:** Replaced placeholder Recovery data with actual user records, implemented recovery scoring, recovery details, mobility logging, daily recovery habits, and weekly recovery summaries. Improved Nutrition progress calculations, settings, recipe logging, date validation, and account isolation.

### PR 3

**Title:** BJJ-113: Save user profile data  
**PR Link:** [https://github.com/Resmeralda/bbj-ios-mobile/pull/18](https://github.com/Resmeralda/bbj-ios-mobile/pull/18)  
**Author:** Maria  
**Reviewers:** Nick (Approved)  
**Merge Date:** December 3, 2026  

**Individual Contribution:** Implemented persistent user profile settings using Cloud Firestore, connected profile editing to authenticated user accounts, synchronized weekly training goals across screens, and ensured profile information remained consistent across application restarts.

### PR 4

**Title:** BJJ-110: Implement role-based access control  
**PR Link:** [https://github.com/Resmeralda/bbj-ios-mobile/pull/19](https://github.com/Resmeralda/bbj-ios-mobile/pull/19)  
**Author:** Maria  
**Reviewers:** Nick (Approved)  
**Merge Date:** December 3, 2026  

**Individual Contribution:** Implemented role-based permissions for Students, Trainers, and Administrators using Firebase Authentication and Cloud Firestore. Integrated administrative functionality with Firebase, including trainer application management, video submission and moderation workflows, and technique library management. Updated Firestore security rules and added automated tests for authorization and account isolation.

### PR 5

**Title:** BJJ-112 and BJJ-114: Fix navigation and dashboard data  
**PR Link:** [https://github.com/Resmeralda/bbj-ios-mobile/pull/20](https://github.com/Resmeralda/bbj-ios-mobile/pull/20)  
**Author:** Maria  
**Reviewers:** Nick (Approved)  
**Merge Date:** December 3, 2026  

**Individual Contribution:** Connected Home dashboard statistics and weekly progress indicators to actual user data. Fixed navigation issues, improved form validation and error handling, added loading and empty states, and removed nonfunctional placeholder controls.

## Additional PR Review Activity

### PR 6

**Title:** Add files via upload  
**PR Link:** [https://github.com/Resmeralda/bbj-ios-mobile/pull/21](https://github.com/Resmeralda/bbj-ios-mobile/pull/21)  
**Author:** Nick  
**Reviewers:** Maria (Review submitted)  
**Merge Date:** December 4, 2026  
**Merged By:** Maria  

**Review Summary:** Reviewed the submitted pubspec update and verified that the pull request contained zero file changes compared to the main branch. The submitted changes were already reflected in main, and no additional code, configuration changes, or application functionality were introduced. All three automated checks passed.

## Commit Activity

**Total Number of Commits:** 19 (17 implementation commits and 2 merge commits)  
**First Commit Date:** November 23, 2026  
**Last Commit Date:** December 4, 2026  

## Individual Contributions

During Sprint 5, my work focused on completing application functionality, improving security and data persistence, resolving integration issues, and expanding automated testing.

- **BJJ-109:** Integrated the Admin Dashboard with Firebase, replacing placeholder administrative functionality with database-connected operations.
- **BJJ-110:** Implemented role-based access control, trainer application management, video moderation, technique management, and Firestore security rules.
- **BJJ-111:** Consolidated duplicate Flutter packages and source files, resolved application issues, restored Recovery functionality, and expanded automated testing.
- **BJJ-112:** Improved application navigation, form validation, error handling, and loading and empty states.
- **BJJ-113:** Implemented persistent user profile data, synchronized weekly training goals, and ensured account-specific data storage.
- **BJJ-114:** Replaced placeholder data with actual user records, completed Recovery and Nutrition functionality, and connected Home dashboard statistics and progress indicators to stored user data.

All five of my authored pull requests received formal approval from Nick before being merged and passed the SonarQube Quality Gate. I also reviewed and merged PR #21, documenting that it introduced no additional file changes.
