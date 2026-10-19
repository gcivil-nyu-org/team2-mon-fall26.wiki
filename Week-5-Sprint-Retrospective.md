| WHAT WAS GOOD | WHAT WAS BAD |
| --- | --- |
| Closed all 19 forecast points: the 7 planned E01 user stories (map, location search, borough/neighborhood, provider and type filters, hotspot profiles and average ratings), the data task and acceptance verification. Official/community source labels were integrated as well. | Story points were not recorded in ZenHub until the end of the sprint. |
| The official data and field mapping were ready early, so implementation used real NYC Open Data records from the start. | Most implementation was merged late in the sprint (October 16 and 18), leaving little time for QA and deployment. |
| Clear story ownership avoided duplicate work, and both pull requests merged without conflicts. | One pull request was merged without a second team member's review. |
| 39 automated tests cover search/filter results, average ratings, data import and source labels. | Deployment and CI were left until the end of the sprint. |
| We provided a Docker setup to make local development easier and keep the application and database environment consistent. |  |

| IDEAS | TO-DO NEXT SPRINT |
| --- | --- |
| Merge smaller pull requests earlier so QA can start mid-sprint. | Set up CI to run the test suite on every pull request. |
| Require at least one approving review before merging into `main`. | Start acceptance checks as soon as each story is merged, not only at the end. |
| Deploy early in the sprint and redeploy after each merge. | Keep the production deployment up to date and demo from it. |
| Estimate every story in ZenHub during Sprint Planning. | |
| Document setup steps for every operating system the team uses. | |
