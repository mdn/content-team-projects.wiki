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

1. at_ten & history_of_mdn: Create one 'History' page, remove both pages & redirect
1. contribute/changelog: Take both this & meta and make into one page for new writing guidelines [D]
1. contribute/howto/ Lists subpages 
1. contribute/howto/migrate_external_content: Remove (archive?), redirect to writing docs. (Schalk): I believe this is all about content suggestions so, we should replace this with the process to follow for this.
1. ??contribute/howto/tag: Out of date, use info in per page template. Remove, redirect
1. contribute/howto/update_css_json_db: Will hopefully soon be out of date. This info should be on the mdn/data repo
1. contribute/processes/content_bug_triage: Out of date, can be removed & redirected [S]
1. contribute/processes/matching_feature_browser_number: This is bcd specific really, it's good info but we need to decide where to put it - move to bcd
1. contribute/processes/short_surveys: This seems like a good contender for the MDN_Feedback repo. We can remove it and create new guidelines, redirect. Initial move to mdn folder top level and tackle with short surveys project.
1. contribute/processes/workstream_assessment: Again probably something for the MDN Feedback repo and review this process. Initially move top level to mdn folder, and tackle as part of content strategy
1. kitchensink: Can't do anything with this at the moment, so we'll leave it until we can (macros are removed)
1. product_advisory_board: Is part of about, can be removed and redirected there. Take any useful info from sub pages and make org wide
We can keep most of the below structures as is, just put them in the right place. Probably a case for index pages to list links to macros, components & page types
1. structures/ Can keep the copy here
1. structures/banners_notices
1. structures/code_examples
1. structures/compatibity_tables
1. structures/live_samples
1. structures/macros: Two sub pages, commonly used & other. Possibly merge into one for macro page. Remove, redirect
1. structures/page_types: Include all of these, as is. One thing that would be nice is to separate the template from the 'How To' or possibly have a blank template
1. structures/quick_links: This has both component and macro in.
1. structures/specifications_table: Macro instructions and more for if a macro isn't suitable. Should be integrated to common macros
1. structures/syntax_sections
1. tools/kumascript: This is related more to yari than writing docs [S]
1. tools/sample_server: Is this a thing anymore? Remove - redirect to examples or similar
1. tools/unsupported_get_api: A yari thing [S]
1. yari/ More yari :) [S]

#### mdn folder done/moved

1. ~~about: Info about licensing, linking. Use info, remove and redirect~~ [TODO: remove page from /content]
1. ~contribute/: Overview - include info in homepage (slightly out of date). Remove, redirect~
1. ~contribute/feedback: How to contribute/get in touch. Use info, remove & redirect~
1. ~contribute/fixing_mdn_content_bugs: Guidance to fixing issues. Use info, remove & redirect~ [S]
1. ~contribute/getting_started: Overview of picking up issues, get set up on GitHub etc... Use info, remove & redirect~ [S]
1. ~contribute/github_beginners: How to get started on GitHub for beginners. Use info, remove & redirect~ [S]
1. ~contribute/github_best_practises: Outline picking up and issue and what to expect. Use info, remove & redirect~ [S]
1. ~contribute/github_cheatsheet:~ Do we need this? (Schalk): I vote we just link to GitHub [S]
1. ~contribute/help_beginners: How to help beginners in the learn forum. Use info, remove, redirect~ [S]
1. ~contribute/howto/add_or_update_bcd: Mostly links to help on bcd itself - can be used in bcd repo info.~ Remove, redirect [S]
1. ~contribute/howto/convert_code_samples_to_be_live:~ Links to adding live samples. Remove, redirect
1. ~contribute/howto/creating_interactive_exercise_help_learning:~ Describes how to hide live sample code & just show result. Use info when describing live samples, remove, redirect
1. ~contribute/howto/creating_edit_page:~ Some info on editing, viewing changes & attaching files. Use info but move to relevant pages. Remove, redirect
1. ~contribute/howto/documenting_css_prop:~ Creating a page for CSS prop. Take relevant info, but can be redirected & removed.
1. ~contribute/howto/document_http_header:~ Creating a page for HTTP header. Take relevant info, but can be redirected & removed.
1. ~contribute/howto/document_web_errors:~ JS errors - should be part of page types. Take relevant info, redirect, remove.
1. ~contribute/howto/report_problem: This is org level because it discusses content & yari - how to raise an issue. Will be included in above docs.~ Remove, redirect [S]
1. ~contribute/howto/entry_glossary:~ Use info for How To Write section, remove, redirect
1. ~contribute/howto/write_api_ref:~ Contains two subpages (webidl & sidebars) Write api should be in How To Write section, sidebars is out of date and should be removed, webidl is useful info and we should look at a way of including it.
1. ~contribute/howto/write_for_seo:~ Include info in general styleguide, remove, redirect
1. ~contribute/localize: Overview of translated-content. Can be included in repo overview, but should be part of mdn/translated-content.~ [Remove, redirect to repo](https://github.com/mdn/content-team-projects/issues/22). [S]
1. ~contribute/markdown_in_mdn:~ Use info for How To Write - includes common components used. Remove, redirect
1. ~~contribute/open_source_ettiquette: This should be org wide, use for home page. [Remove, redirect](https://github.com/mdn/content-team-projects/issues/23)~~
1. ~contribute/where_is_everything: List of repos~, use, remove & redirect [S]
1. ~guidelines/code_guidelines:~ A few sub pages for different code examples - might be worth putting alongside each page type. Use info, redirect, remove
1. ~guidelines/convention_definitions:~ This is actually deprecated, obsolete and how to remove/archive pages. Need a page for delete/archive/move, but deprecated/obsolete probably can be rolled into page types/components
1. ~guidelines/does_this_belong_on_MDN:~ Use for What We Document. Remove, redirect
1. ~guidelines/editorial:~ Editorial policies - same as above
1. ~guidelines/json_structured_data:~ Obsolete, remove
1. ~guidelines/video:~ Roll into Images & Media, remove, redirect
1. ~guidelines/writing_style_guide:~ Use for new Writing Style Guide and some bits for general page overview, remove, redirect

### There's a related folder

1. index.md - not a great deal of useful stuff here
1. ~criteria_for_inclusion~ - include in what we write
1. ~process_for_selection~ - include in what we write section - but as own page 'How to apply'
1. ~project_guidelines~ - same as above
1. imsc - either keep in related folder - or move to web??

### Also check the meta site

## Notes

- [ ] Is there an org level way of mentioning the MDN team (for bat signal)?
- [ ] Does github have a way to tell people when these docs have changed?

### Discussions

19.04.22: Started creating a new sidebar structure based on reader flow & splitting up writing with governance

22.04.22: _How_ should we write this? There's things which are org wide & not specific to content - does that influence where these docs are, or should they be split?
