## Overview

This is the tracking doc for the MDN Content teams project: Contributors Docs

The approach would be to define two major sections for the docs:
- Help for contributors
- Guidelines for core team and maintainers (NB some of this bleeds into organisation wide governance, but we'll keep it focussed on content for now and expand for org wide later)

We'll write anything pertaining to the tasks below, then we will look to move and update existing documentation that is on GitHub and MDN itself. We can define this better once the initial content is written.

## Tasks

Each of these will be converted into its own issue when work is undertaken and linked here:

- [ ] Change the name - it's the MDN Contributor's Handbook (maybe tbd)
- [x] ~Update style~
- [ ] Create sidebar to reflect below (we can do this bit by bit)

### Pages

- [x] Home https://github.com/mdn/content-team-projects/issues/13 [1. 3. 5.]
  - ~Explain MDN is open source~
  - ~Link to two areas: Contribution & Governance~
  - ~Etiquette/Code of Conduct/CPG etc...~
  - ~How to get in touch/ask questions/get help~

#### Community (this will be org wide - we can be content specific within the different subject areas)

- [x] Landing page https://github.com/mdn/content-team-projects/issues/15 https://github.com/mdn/content-team-projects/issues/16 and https://github.com/mdn/content-team-projects/pull/24
  - Ways to contribute: Fixing issues, Learn forum, Translated content [11.]
  - Quick start guide (for people who are familiar with git) link to more detailed guide
  - Overview of other repositories (examples, data, bcd) [13. 23. 31. 34.]
  - How MDN works (yari, kuma, translated content, deployment time) [27. 34.]
  - Etiquette/Code of Conduct/CPG etc... [29.]
  - How to get in touch/ask questions/get help (matrix)
- [ ] Get started with GitHub and the content repository [8. 16.]
- [ ] Issues (raising, finding, triaging)
  - Best way to contribute is fixing issues [7. 6. 9.]
  - Overview of issue labels
  - Issues on other repositories
  - Triaging issues [30.]
- [ ] Pull requests
  - Opening a pull request
  - What to expect from a review
  - Pull requests we accept (external links, batch changes, batch grammer updates)
  - Reviewing pull requests
  - PRs we accept
- [ ] Helping with the Learn forum [11.]
- [ ] Users & teams
  - Requesting access - requesting to be part of teams
- [ ] Contributor spotlight
- [ ] Changelog [4.]

[21. 32. 33. 34. 43. 54. 56. 57.]


#### How To Write

- [ ] How to write https://github.com/mdn/content-team-projects/issues/17
  - What we document (different languages, sections) [37. 38.]
  - Researching technology (process for finding out what's technically correct) [4.]
    - webidl [25.]
  - Writing style guide [26. 28. 41.]
  - [ ] General page structure overview [41. 45. 47. 52.]
    - Markdown (consistency in elements) [36.]
    - Frontmatter [22.]
  - [ ] Different page types
    - [ ] List different page types & instructions with page templates [50.]
      - HTML
      - CSS [17.]
      - JS [19.]
      - Web API [25.]
      - Learn
      - Glossary [24.]
      - HTTP [18.]
etc... (There's lots here)
  - Macros [49. 51. 52.]
  - Code examples [14. 15. 35. 46. 48. 53.]
  - Images & media [40.]
  - Attribution, copyright, licensing (see mdn/about)
  - Removing/moving pages [36.]
- [ ] Changelog (can we check git history for this


### Existing docs (GitHub & MDN)

Copy and re-write information. We'll move/update existing docs at the end of the project

#### mdn folder

1. at_ten & history_of_mdn: Create one 'History' page, remove both pages & redirect [FOR LATER]
1. contribute/changelog: Take both this & meta and make into one page for new writing guidelines [MAKE CHANGLOGS AUTOMATED FOR REPOS, ADD CHANGLOG FILE TO WRITING DOCS: NO CONTENT, delete this page and redirect to new fresh changlog] (Writing docs)
1. contribute/howto/ Lists subpages [DELETE redirect to writing docs index] (Writing docs)
1. contribute/howto/migrate_external_content: Remove (archive?), redirect to writing docs. (Schalk): I believe this is all about content suggestions so, we should replace this with the process to follow for this. [FOR LATER]
1. ~contribute/howto/tag: Out of date, use info in per page template. [DELETE, redirect] (Writing docs)~
1. contribute/howto/update_css_json_db: Will hopefully soon be out of date. This info should be on the mdn/data repo [DELETE, take info for mdn/data, redirect to there] (Community docs)
1. contribute/processes/content_bug_triage: Out of date, can be removed & redirected [FOR LATER]
1. contribute/processes/matching_feature_browser_number: This is bcd specific really, it's good info but we need to decide where to put it - move to bcd [CATCH UP WITH VINYL, DELETE redirect to bcd]
1. contribute/processes/short_surveys: This seems like a good contender for the MDN_Feedback repo. We can remove it and create new guidelines, redirect. Initial move to mdn folder top level and tackle with short surveys project. [FOR LATER]
1. contribute/processes/workstream_assessment: Again probably something for the MDN Feedback repo and review this process. Initially move top level to mdn folder, and tackle as part of content strategy [FOR LATER]
1. kitchensink: Can't do anything with this at the moment, so we'll leave it until we can (macros are removed) [LEAVE]
1. product_advisory_board: Is part of about, can be removed and redirected there. Take any useful info from sub pages and make org wide
We can keep most of the below structures as is, just put them in the right place. Probably a case for index pages to list links to macros, components & page types [FOR LATER]
1. ~structures/ Can keep the copy here [THESE AND ALL BELOW CAN BE MOVED TO new page structures] (writing)~
1. ~structures/banners_notices~
1. ~structures/code_examples~
1. ~structures/compatibity_tables~
1. ~structures/live_samples~
1. ~structures/macros: Two sub pages, commonly used & other. Possibly merge into one for macro page. Remove, redirect~
1. ~structures/page_types: Include all of these, as is. One thing that would be nice is to separate the template from the 'How To' or possibly have a blank template~
1. ~structures/quick_links: This has both component and macro in.~
1. ~structures/specifications_table: Macro instructions and more for if a macro isn't suitable. Should be integrated to common macros~
1. ~structures/syntax_sections~
1. tools/kumascript: This is related more to yari than writing docs [S] [FOR LATER]
1. tools/sample_server: Is this a thing anymore? Remove - redirect to examples or similar [FOR LATER]
1. tools/unsupported_get_api: A yari thing [S] [FOR LATER]
1. yari/ More yari :) [S] [FOR LATER]

#### mdn folder done/moved

1. ~about: Info about licensing, linking. Use info, remove and redirect~ [DELETE redirect] (writing)
1. contribute/: Overview - include info in homepage (slightly out of date). [DELETE - check rest of folder - redirect to new writing landing page] (community)
1. contribute/feedback: How to contribute/get in touch. Use info, remove & redirect [DELETE, redirect to get in touch] (community)
1. contribute/fixing_mdn_content_bugs: Guidance to fixing issues. Use info, remove & redirect [DELETE, redirect] (community)
1. contribute/getting_started: Overview of picking up issues, get set up on GitHub etc... Use info, remove & redirect [DELETE, redirect] (community)
1. contribute/github_beginners: How to get started on GitHub for beginners. Use info, remove & redirect [DELETE, redirect] (community)
1. contribute/github_best_practises: Outline picking up and issue and what to expect. Use info, remove & redirect [DELETE, redirect] (community)
1. contribute/github_cheatsheet: [DELETE, redirect] (community)
1. contribute/help_beginners: How to help beginners in the learn forum. Use info, remove, redirect [DELETE, redirect] (community)
1. contribute/howto/add_or_update_bcd: [CHECK IN WITH VINYL]
1. contribute/howto/convert_code_samples_to_be_live: [DELETE, redirect] (writing)
1. contribute/howto/creating_interactive_exercise_help_learning: [DELETE, redirect] (writing)
1. ~contribute/howto/creating_edit_page: [DELETE, redirect] (writing)~
1. ~contribute/howto/documenting_css_prop: [DELETE, redirect] (writing)~
1. ~contribute/howto/document_http_header: [DELETE, redirect] (writing)~
1. ~contribute/howto/document_web_errors: [DELETE, redirect] (writing)~
1. contribute/howto/report_problem: [DELETE, redirect] (community)
1. ~contribute/howto/entry_glossary: [DELETE, redirect] (writing)~
1. ~contribute/howto/write_api_ref: [DELETE, redirect] (writing)~
1. ~contribute/howto/write_for_seo: [DELETE, redirect] (writing styleguide)~
1. contribute/localize: Overview of translated-content. [DELETE, redirect to translated content] (community)
1. contribute/markdown_in_mdn: [DELETE, redirect] (writing)
1. contribute/open_source_ettiquette: [DELETE, redirect] (community)
1. contribute/where_is_everything: List of repos, [DELETE, redirect] (community)
1. ~guidelines/code_guidelines: [DELETE, redirect] (writing - styleguide)~
1. ~guidelines/convention_definitions: This is actually deprecated, obsolete [DELETE, redirect] (writing)~
1. ~guidelines/does_this_belong_on_MDN: [DELETE, redirect] (writing)~
1. ~guidelines/editorial: [DELETE, redirect] (writing)~
1. guidelines/json_structured_data: [DELETE, redirect] (writing structures)
1. guidelines/video: [DELETE, redirect] (writing)
1. ~guidelines/writing_style_guide: [DELETE, redirect] (writing)~

### There's a related folder

1. index.md - not a great deal of useful stuff here
1. ~criteria_for_inclusion [DELETE, redirect] (writing)~
1. ~process_for_selection [DELETE, redirect] (writing)~
1. ~project_guidelines [DELETE, redirect] (writing)~
1. imsc [MOVE TO web]

### Also check the meta site

## Notes

- [ ] Is there an org level way of mentioning the MDN team (for bat signal)?
- [ ] Does github have a way to tell people when these docs have changed?

### Discussions

19.04.22: Started creating a new sidebar structure based on reader flow & splitting up writing with governance

22.04.22: _How_ should we write this? There's things which are org wide & not specific to content - does that influence where these docs are, or should they be split?
