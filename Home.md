# GEMINI Working Group meeting notes & actions
from March 2021 onwards

## 2026-10-07
Attendees: Jo Cook, Elena Robu, Colm Walsh, James Passmore

* Jo is stepping down from the Chair position - a replacement is needed
* AGI needs to be contacted - Jo to email AGI and include the active members of the group
* Jo to check on the GitHub workflow and email Elena, James and Colm information on access and know-how

### Actions

* Jo to email AGI and include the active members of the group
* Jo to check on the GitHub workflow and email Elena, James and Colm information on access and know-how


## 2026-07-01
Attendees: Jo Cook, Rob Walker, Elena Robu, Colm Walsh

### Issues reviewed

**For Review:**
* #20 - James not here, not discussed
* #26 - will be included in the next minor release
* #29 - to be discussed at a future meeting in Peter P.'s presence
* #30 - Colm to take this to MEDIN and check for the appropriate email address to be added to the suggested text
* #33 - change to guidance will be made to recommend the codelist suggested by Peter P.
* #35 - confirmed to be closed
* #41 - wait until DCAT mapping consultation period finishes
* #45 - will be included in the next minor release
* #59 - Ed not present to review
* #81 - confirmed to be closed, Elena to open a new issue for updating the Operational Guide section of the guidance -  https://agiorguk.github.io/gemini/1054-operational-guide.html to include the Astun CSV import
* #121 - Jo to progress
* #170 - not clear whether the diagram answers the original question, to discuss at the next meeting

### Actions
* Jo to create a project for minor releases and include issues identified as candidates
* Elena to open a new issue for updating the Operational Guide section of the guidance -  https://agiorguk.github.io/gemini/1054-operational-guide.html to include the Astun CSV import

Next meeting: 02 Sept 2026


## 2026-05-06
Attendees: Elena Robu, Peter Parslow

* Reviewed open issues: 
  * https://github.com/agiorguk/gemini/issues/33, 
  * https://github.com/agiorguk/gemini/issues/35,
  * https://github.com/agiorguk/gemini/issues/41,
  * https://github.com/agiorguk/gemini/issues/26,
  * https://github.com/agiorguk/gemini/issues/107

Next meeting: 01 July 2026

## 2026-03-04
Attendees: Elena Robu, Jo Cook, Peter Parslow, James Passmore, James Reid, Colm Welsh

### General discussion points

* INSPIRE changes: 
  * committee discussion on recently announced changes

* AGI URLs:
  * Jo is in conversation with the AGI to address broken links to GEMINI-related pages
  * Jo to check if GitHub pages are indexable by search engines

### Issues reviewed

**For Review:**
* [#20](https://github.com/agiorguk/gemini/issues/20): James to have a look and open a PR to add encoding examples to the documentation
* [#121](https://github.com/agiorguk/gemini/issues/121): Jo to update Purpose and Meaning and Guidance statements in the services section
* [#46](https://github.com/agiorguk/gemini/issues/46): Peter to update the guidance with the encoding examples and an additional optional value in the domain

**To go live:**
* changes to be reviewed and a comment to be addressed to Jo to put live

Next meeting: 06 May 2026

## 2026-01-21
Present: Jo Cook, Peter Parslow, Colm Welsh, James Reid, Edward Lewis, Elena Robu

### Overview

Introduction of a new member- Elena Robu. Issues with "To Implement" and "To Review" status have been discussed and updated or, where relevant, closed, as detailed below.

### Issues reviewed

**To Implement:**
* https://github.com/agiorguk/gemini/issues/46 - Elena to check in GeoNetwork if a keyword type would be accepted. BGS example record of using this: https://metadata.bgs.ac.uk/geonetwork/srv/eng/catalog.search#/metadata/1c448726-43a2-3c7f-e063-0937940a7874. Item moved to "For Review"

**For Review:**
* https://github.com/agiorguk/gemini/issues/50 - Jo to make the suggested change.
* https://github.com/agiorguk/gemini/issues/68 - no Gemini change required. Issue closed.
* https://github.com/agiorguk/gemini/issues/107 - Elena to remove links from the pages that mention the old content and create an "archive" folder to keep it.
* https://github.com/agiorguk/gemini/issues/20 - Elena to check for an example
* https://github.com/agiorguk/gemini/issues/26 - leave as is for the time being. Jo to take some time to review the necessary set of tasks for implementing this. It should be included as an optional element, with a default value.
* https://github.com/agiorguk/gemini/issues/29 - outstanding action on Jo. issue re-assigned from Peter to Jo.
* https://github.com/agiorguk/gemini/issues/30 - outstanding action on Colm.

Next meeting: 4th March 2026

## 2025-11-05

Present: Jo Cook, James Passmore, Peter Parslow

* https://github.com/agiorguk/gemini/issues/15 was actioned and fixed in commit https://github.com/agiorguk/gemini-schematron/commit/d33009e0f72e169910ce86b4dedfad8ba4694820 but it needs double-checking before closing
* https://github.com/agiorguk/gemini/issues/26 it was agreed that a new element (optional and hence non-breaking) is required to hold the Metadata License Constraint. This requires a new task with associated sub-issues for updating the guidance, templates or snippets and so on.
* https://github.com/agiorguk/gemini/issues/21 (SRS for services) will be a breaking change. It will be required for some types of service. Initially we will add a "heads up" warning to the supplemental schematron to advise of this. The actual change will be implemented in a future release.
* https://github.com/agiorguk/gemini/issues/160 (date-time in fractions of a second, and including time-zones). It was established that neither fractions of a second or time-zones in date-time elements cause invalid records in either Gemini or data.gov.uk, and there is a practical use-case for both. Examples of the format and additional guidance to be added.
* https://github.com/agiorguk/gemini/issues/121 and https://github.com/agiorguk/gemini/issues/115 are to be resolved by changing "data" to "data resource" throughout the documentation. This is not, however, a blanket change and therefore each instance needs to be checked on a case-by-case basis.
* https://github.com/agiorguk/gemini/issues/80 (proper forms of resource locator). Correct text for the guidance was identified and the elements where it needs to be changed.
* General: A new project has been created to store issues that have been identified as breaking changes. See https://github.com/orgs/agiorguk/projects/2. Issues https://github.com/agiorguk/gemini/issues/15 and https://github.com/agiorguk/gemini/issues/21 have been added, and removed from the general working project.
* General: New Chair required! Jo Cook wishes to step down from handling meeting organisation due to a job change. All members to ask around to try and find a replacement.

## 2025-03-05

Present: Jo Cook, James Passmore, James Reed

* We verified that PR https://github.com/agiorguk/gemini/pull/181 had indeed fixed all the referenced issues on the live site- all issues closed and removed from project https://github.com/orgs/agiorguk/projects/1/views/1
* For https://github.com/agiorguk/gemini/issues/15 the consensus was that since a representative sample of records have been found to use both `spatial resolution` and `equivalent scale`, that enforcing the use of one OR the other would be counter-productive. The "strong recommendation" to use one, and in preference to use `spatial resolution`, should be added to the Gemini Supplemental Schematron.
* For https://github.com/agiorguk/gemini/issues/4 we discussed the possible use-cases for negative dates and settled on a potential (non-breaking) guidance change
* https://github.com/agiorguk/gemini/issues/77 further tests are needed to establish whether the proposed change affects existing a significant number of records or not- prior to a decision on whether to push it to a new release of Gemini
* https://github.com/agiorguk/gemini/issues/29- there was general agreement on making the use of `gmx:anchor` in  keyword citations rather than `gco:characterString`- but as a recommendation rather than a requirement. This involves a minor change in the guidance (changing from "shall" to "should"). Further work is needed to finalise the encoding examples.


## 2025-01-22
Present: Jo Cook, Peter Parslow, James Passmore, Rob Walker, Colm Walsh

### Overview
We progressed a number of issues, concentrating on those in the "PR merged to Dev" (all covered) and "For review" columns. Some we recognised had gone live and could be closed. Others we agreed should go live, and renamed the "final" column "To go live". Some were pushed back to "In progress" or "To do".

### Details

* https://github.com/agiorguk/gemini/issues/118 close as not to be implemented
* https://github.com/agiorguk/gemini/issues/119 close as not to be implemented
* https://github.com/agiorguk/gemini/issues/5 close as already live
* https://github.com/agiorguk/gemini/issues/77 see discussion documented in comment; revert to "In progress"
* https://github.com/agiorguk/gemini/issues/115 discuss & agree; more to 'to implement' but check that doing so doesn't break #122
* https://github.com/agiorguk/gemini/issues/122 move to "PR merged to Dev", not "to go live" because part will be supeceded by #115
* https://github.com/agiorguk/gemini/issues/116 see discussion documented in comment; revert to "In progress"

## 2024-09-04
Present: Jo Cook, Peter Parslow, James Reid, Edd Lewis

Apologies: Colm Walsh

### Overview

We clarified the actions on a couple of long-standing issues then focused on the issues marked as "to review" in the [project](https://github.com/orgs/agiorguk/projects/1). Several issues were confirmed as resolved, often as part of work on other issues. 

### Details

* Issues [61](https://github.com/agiorguk/gemini/issues/61) and [17](https://github.com/agiorguk/gemini/issues/17) have an agreed text and are therefore moved to "to implement"
* Issue [96](https://github.com/agiorguk/gemini/issues/96) is now merged and therefore moved to "completed"
* Jo to check that issues in "completed" are actually in live and can therefore be closed
* Issue [6](https://github.com/agiorguk/gemini/issues/6) has been resolved while resolving other issues so has been closed and removed from the project
* Issue [21](https://github.com/agiorguk/gemini/issues/21) needs input from James Passmore so has been parked
* Issue [59](https://github.com/agiorguk/gemini/issues/59)- guidance on using DOI as a resource identifier to be strengthened
* Issues [104](https://github.com/agiorguk/gemini/issues/104), [64](https://github.com/agiorguk/gemini/issues/64) and [82](https://github.com/agiorguk/gemini/issues/82) are confirmed as resolved and therefore closed
* For Issue [26](https://github.com/agiorguk/gemini/issues/26) the way forward was agreed but from an implementer's perspective it will imply some development work (though it's non-breaking) so it has been tagged as a release issue

## 2024-07-03
Present: Jo Cook, Peter Parslow, James Passmore

Minutes not taken

## 2024-05-01
Present: Jo Cook, Peter Parslow, Colm Walsh, James Passmore, James Reid
Apologies: Michael Tink

### Issues Updated

* [DD3 R7. Where possible, add Schema.org “corresponding element” entries to GEMINI elements #41](https://github.com/agiorguk/gemini/issues/41) @PeterParslow to update table, then @archaeogeek to update elements with equivalent mappings, also publish this table as guidance. Issue moved from To do to In Progress
* [(an attendee Geospatial Commission Data Discovery project workshop 28 Nov 2020) Suggestion we explicitly default the metadata to CC-0 (or equivalent) #26](https://github.com/agiorguk/gemini/issues/26) This might be better as guidance rather than an explicit instruction. Assigning to **James Passmore** with assistance from **Peter Parslow** to create initial page
* [2021-02 Query about multiplicity of Limitations on Public Access/Use Constraints (Sean Gaffney, MEDIN)](https://github.com/agiorguk/gemini/issues/20) Better examples of different otherconstraints elements are required! **Everyone** to add examples so we can discuss and pick the most representative
* [Discussion to clarify interpretation of Limitations on Public Access and Use Constraints #61](https://github.com/agiorguk/gemini/issues/61) **Jo Cook** to have a go at an initial form of words for the guidance to take into account both this issue and https://github.com/agiorguk/gemini/issues/17. An example encoding will be needed too

### Release of Updates to Live Site

[https://github.com/agiorguk/gemini/pull/148](https://github.com/agiorguk/gemini/pull/148) represents changes made to the dev site and branch since November 2023 that can now be published to the Live site. Peter Parslow has reviewed and approved this and updated the Change Log summary. **(Merged 2024-05-13)**


## 2024-03-13
Present: Jo Cook, Rob Walker, Michael Tink

No issues changed- we just introduced Michael to the project and described how things work

## 2024-01-10
Present: Jo Cook, Peter Parslow, Rob Walker, Colm Walsh

### Issues Closed

[ DD3 R1 Introduce GEMINI in the context of wider principles #31 ](https://github.com/agiorguk/gemini/issues/31)
* A new intro page has been written and published to live (https://agiorguk.github.io/gemini/1037-uk-gemini-introduction.html) and the link from the main AGI website (https://www.agi.org.uk/uk-gemini/) now points to that page

### Issues Updated

[ 2020-25 Conformity specification date (INSPIRE Validator; Peter) #12 ](https://github.com/agiorguk/gemini/issues/12)
* Moved to *to implement*
* @archaeogeek to change guidance point 1 to "shall" rather than "must" and remove references to services
* @archaeogeek also to review services guidance

[ Spatial reference system: encoding example with authority - is this still valid? #28 ](https://github.com/agiorguk/gemini/issues/28)
* Moved to *to implement*
* @archaeogeek to change description for example three in https://agiorguk.github.io/gemini/1062-gemini-datasets-and-data-series.html#17 to "Example Three - encoding example with ISO 19115 authority, as generally described [Extended metadata/additional elements](https://www.agi.org.uk/gemini/40-gemini/1051-uk-gemini-v2-2-specification-for-discovery-metadata-for-geospatial-resources/#extended)"

[ Metadata for services: keyword encoding guidance example for INSPIRE Part D.4 uses character string when INSPIRE recommend gmx:anchor #29 ](https://github.com/agiorguk/gemini/issues/29)
* This issue has been published to dev and awaits publication to live

[ Improve guidance on use of and registering additional GEMINI profiles (was Request to register an additional GEMINI profile) #30 ](https://github.com/agiorguk/gemini/issues/30)
* Moved to *for review*

[ DD3 R14 Alternative title: guidance #50 ](https://github.com/agiorguk/gemini/issues/50)
* This issue has been published to dev and awaits publication to live

## 2023-11-01
Present: Jo Cook, Peter Parslow, Rob Walker, James Reid, James Passmore

[2020-28 Spatial resolution preferred over Equivalent scale (Sean Gaffney, October 2020)](https://github.com/agiorguk/gemini/issues/15)
* James encountered an issue with the DGU CSW endpoint so was unable to test this (which may have since been fixed)
* If not, Jo to send SSDI CSW to James for testing

[2020-13 Text for guidance on use of service metadata elements (from Sean, April 2020)#3 ](https://github.com/agiorguk/gemini/issues/3)
* Jo created new issues but forgot to add them to the project so she will do that

[2020-25 Conformity specification date (INSPIRE Validator; Peter)](https://github.com/agiorguk/gemini/issues/12)
* Peter to do a PR

[Metadata for services: keyword encoding guidance example for INSPIRE Part D.4 uses character string when INSPIRE recommend gmx:anchor](https://github.com/agiorguk/gemini/issues/29)
* Peter to do a PR

[Request to register an additional GEMINI profile](https://github.com/agiorguk/gemini/issues/30)
* Initial issue is out of date
* Jo to close and create new guidance issue- actually Jo edited the title to keep the discussion

[2020-31 ISO 19139 Code list locations](https://github.com/agiorguk/gemini/issues/18)
* Peter to do a PR

[How to manage & publish GEMINI pages](https://github.com/agiorguk/gemini/issues/64)
* Jo to add link to the documentation for publishing and get someone new (eg who hasn't already made some changes) to review

[Document (and possible change) the GEMINI versioning/release rules](https://github.com/agiorguk/gemini/issues/27)
* Jo to reword Principle 3

[2020-29 Some need to provide author names not roles (Graham Parton, Science and Technology Facilities Council / Rutherford Appleton)](https://github.com/agiorguk/gemini/issues/16)
* James P to do some new guidance on use of personal names vs role names in contact or point of contact

[2020-30 Limitations on public access should reference the UK Regulations for allowable reasons, not just the EC Directive (John Dixon, Defra)](https://github.com/agiorguk/gemini/issues/17)
* Peter to produce a new page showing UK Regulations, plus link to it from the element guidance

[2021-03 Spatial reference system should not be required for Service records (Peter Parslow, Feb 2021)](https://github.com/agiorguk/gemini/issues/21)
* This requires a guidance change plus a check in the optional schematron

AOB:
Move to meetings every 2 months (therefore cancelling December meeting)









## 2023-10-04
Present: Jo Cook, Peter Parslow, Colm Walsh, James Reid, James Passmore, Rob Walker, Edd Lewis

Prelims:
* The work to move the Gemini documentation to GitHub is now complete. Links from the AGI website forward to GitHub. We can now move forward with addressing the issues that are outstanding in the project. Yay!

[With AGI to Publish](https://github.com/agiorguk/gemini/projects/1#column-13597019)
* All items in this board are to be reviewed since they may well have been included in the version that is now live. Those that have been included in the live site can be closed or moved to a review column
* This board can then be closed or renamed as needed

ACTION: 
* Peter to review

[Pending Release](https://github.com/agiorguk/gemini/projects/1#column-13764278)
* All issues in this board need an editorial check (as above)

ACTION: 
* Peter to review (I think...)

[2020-28 Spatial resolution preferred over Equivalent scale (Sean Gaffney, October 2020)](https://github.com/agiorguk/gemini/issues/15)
* As per the discussion on the issue this is a breaking change (sort of) but the impact could be lessened by moving the new rule into the supplemental schematron where it should be handled as a report rather than a validation failure.
* Guidance to be strengthened as per discussion

ACTION: 
* James P to run his new schematron rule over all the DGU records to see if it does impact on any of them
* Move issue to "To Implement" board

[2020-13 Text for guidance on use of service metadata elements (from Sean, April 2020)#3 ](https://github.com/agiorguk/gemini/issues/3)
* Sean worked through all the issues he could find- these need converting into separate issues. This issue can then be closed.

ACTION:
* Jo to convert

[2020-25 Conformity specification date (INSPIRE Validator; Peter) #12 ](https://github.com/agiorguk/gemini/issues/12)

ACTION:
* Peter to review

[ Metadata for services: keyword encoding guidance example for INSPIRE Part D.4 uses character string when INSPIRE recommend gmx:anchor #29 ](https://github.com/agiorguk/gemini/issues/29)
* This is a recommendation that should be strengthened after more recent best practice guidance, though it can't be validated.
* The encoding examples and guidance need updating

ACTION:
* Jo to ensure Colm has edit access
* Jo to fix existing table formatting issue (fixed locally but looks different in live and dev!)
* Colm to update guidance

[ Request to register an additional GEMINI profile #30 ](https://github.com/agiorguk/gemini/issues/30)
* The actual request (to register the Ordnance Survey metadata profile) is no longer needed, but some guidance on extensions to Gemini should be provided since it has been included in the UK Geospatial Data Standards Register
* Some guidance text could probably be added to https://agiorguk.github.io/gemini/1037-uk-gemini-standard-and-inspire-implementing-rules.html or to https://www.agi.org.uk/uk-gemini/

ACTION:
* Jo to close this issue and create one that's more fitting
* Colm to come up with draft text

General:
* Jo to make today's meeting a monthly recurring meeting
* Jo to write up these meeting notes


## 2022-11-29
Present: Jo Cook, Peter Parslow, Colm Walsh, James Reid, Edd Lewis, Simon Roberts 

Apologies: James Passmore

First:
* Jo showed the work she'd done in her own GitHub repositories to show that we can have two separate flow lines for "dev" and "live". This would allow us to trial fixes/changes and then set them live when the group agrees
* We agreed that this approach is great

ACTION: Jo to migrate it across to two repositories within the agiorguk GitHub

* We can then work a bit more on styling to make it acceptable to AGI Council
* In parallel, we will check each of the migrated pages to ensure the content is the same as the currently published content

ACTION: Jo to create issues/tasks/GitHub project to manage this checking

ACTION: Once created, all members to check some pages!

Second:
Peter handed over the leadership of the group to Jo.

## 2022-07-08
Present: Jo Cook, Peter Parslow, Colm Walsh, James Reid, Edd Lewis tried a few times to join but had technical issues

Apologies: Simon Roberts

* Jo showed what she has done to migrate the GEMINI content to https://agiorguk.github.io/gemini/.
* Jo (& Peter) will have another look at styling it more like AGI. (Thanks to James P for his suggestions)
* Jo will draft a process to document the balance of openness and control that we need
* Peter mentioned that he has 'handed in his notice' to AGI for the role of WG lead

## 2022-04-11
Present: Peter Parslow, Jo Cook (archaeogeek), James Reid, James Passmore (nmtoken), Colm Walsh (coalsh)

Jo presented what she has achieved using AsciiDoctor (rather than Metanorma), viewable at https://github.com/archaeogeek/gemini. This ticks various boxes for us: 
* include files allow common management of common text, at any level
* attributes also support some of the commonality
* .adoc files are fairly easy to understand, so a wider group of members will be able to process changes in comparison to the current large XML document
* fragmenting the elements into separate .adoc files looks useful
* even the Docker / AsciiDoctor GitHub action is a more widely understood technology than the XSLT & send HTML to AGI approach

We agree to complete the technical switch using the currently published content, and then make changes equivalent to the 'pending' changes already processed into HTML files sent to AGI. We expect AGI to create redirects for each of the pages from their current addresses to addresses on GitHub "pages".

Jo will continue to work on the CSS styling (Peter available to help) aiming to get colours & fonts consistent (even though they aren't at the moment!) and acceptable to AGI Council. She will then ask them what else (of the current page layout) they would like us to duplicate/impersonate.

Jo will have a think about how to manage releases; we agreed that some changes need to be batched into releases, whilst others can be immediate. We therefore need some mechanism to achieve this.

We'll meet again when the styling is presentable to Council and to discuss any changes we'll need to make to our workflow.

## 2021-11-12
Present: Peter Parslow, James Reid, Jo Cook, Sean Gaffney

Jo reported that getting started with Metanorma is pretty straight forward (Docker image). Loading simple HTML files - after converting them to ASCII Doc  - was straight forward (tried two tools). You can then apply "flavours" (e.g. ISO style standard, OGC style standard) - those worked well. We'd need to create our own "AGI flavour" (either using YAML or Ruby) - YAML took a lot of effort to get any result, and hit a Ruby error (which she thinks can be avoided/fixed). So she thinks it should be reasonably OK to make it "look AGI like". When we have a Docker image with our flavour, we could hook it up to a GitHub action.

We could handle our common content (service / dataset) in a "pre-Metanorma" step processing something to generate the three ASCII doc files.

Peter will investigate ASCII Doc "include files"? or transforming from our XML content?

Jo will continue (after late November), and share what she has achieved then.

## 2021-10-22
Present: Peter Parslow, Jo Cook, Sean Gaffney
Apologies: James Reid

**Agenda**:

Main aim: decide how to manage / publish the GEMINI content / pages using GitHub.

Other item: possibility of a "UK Standards Meet-up/Webinar"? (Jo)

**Notes**
Jo happy to put a bit of time in to translating current pages to work as input to Metanorma, in order to discover how we can handle the common content & any other complexities. Metanorma would have the advantage of enabling production of a PDF version of (some of) GEMINI.

Next meeting: 12th November

## 2021-10-06
Present: Peter Parslow, Sean Gaffney, James Reid, Edd Lewis, James Passmore, 
Apologies: Jo Cook (leave)

Metanorma: needs a style template set up first, which is often contracted to the organisation (but is documented). We don't know if it supports our 'common content'/styling requirement. 

GitHub Pages (Jekyll static pages): 

Write in ASCII Doc leaves options for publishing using Metanorma or others. Internally, Metanorma uses XML, but it can take ASCII Doc (& others) as input.

Should consider:
* one off skills/work to get from where we are to where we want to be
* the skills required to then maintain the document, however marked up
* the tool for publishing from that

We discussed the pros & cons of maintaining the content in AsciiDoc or HTML, but still don't consider we are equipped to make a call. James P urged us to remember that so long as the change from the current system is lossless, the choice of approach is not a 'for ever' decision.

WG members to look at https://github.com/agiorguk/gemini/blob/main/resources/Readme.md

### AOB
Sean encouraged us to look at his two issues, at least to advise MEDIN: #68 and #69

## 2021-09-09
Present: Peter Parslow, Sean Gaffney, James Reid. Then James Passmore after we'd finished.
Apologies: Jo Cook, Edd Lewis

Edd reports:
"Metanorma does work quite nicely & I personally like the idea of using common tooling with OGC/ISO 

I haven’t yet managed to get it to deploy to GitHub Pages automatically"

Brief discussion: 
* the fact that we'd like to get back to actually improving GEMINI! We don't really feel that deciding/selecting a publication process is "our job"
* possible pros & cons of Metanorma and 'native HTML' publication
* the list of GEMINI pages at https://github.com/agiorguk/gemini/blob/main/resources/Readme.md
* we need to push for agreement of a quorum: perhaps four? But we haven't had four people at a meeting since late July.
* Peter will close https://doodle.com/poll/vb6wq3ckxtpip7g8 this afternoon; Sean now can't make 7th October; James would prefer not the afternoon of 7th

## 2021-08-26
Present: Peter Parslow, Simon Roberts (briefly), Edd Lewis
Apologies: Jo Cook, Sean Gaffney, Simon Roberts

Brief discussion on Peter's contribution to https://github.com/agiorguk/gemini/issues/64. We need to get more members to interact there and/or attend.

## 2021-08-16
Present: Peter Parslow, Simon Roberts, Edd Lewis
Apologies: Jo Cook

DELETE 1. update on AGI Council & amending content on the website (Jo)
2. how to manage the content on GitHub (Edd)

Following an approach that OGC use to publish standards from GitHub, he has the static pages converted to Markdown from which he can generate very plain HTML - with no styling. Needs some more work on 'build' from Markdown to styles.

Perhaps more importantly, how to produce two pages with a lot of common content? "Docsy" should support this. There are other possible systems. We believe Jo has experience too.

Peter to ask Gobe what OGC use.

Some discussion of issues:
#3 Sean to continue and to group the changes into 'easy' and 'requires discussion'
#12 further work required to make it actually user friendly - a new action on Peter
#29 need others to confirm whether it is actually non-breaking
#30 some further thought will be needed

## 2021-07-29
Present: Peter Parslow, Sean Gaffney, Simon Roberts, Jo Cook
Apologies: Edd Lewis

Introducing Simon Roberts of Improvement Service (Scottish local authorities)

Jo reported that AGI Council support the idea of moving some or all of the GEMINI pages to GitHub (for management & publication). AGI Council require a written description of our control/publication process. They don't need an exact match of style, but want it recognisably AGI. The GEMINI pages are among the most visited pages of the AGI site. Suggestion: move the "element" pages. 

Simplest: pages exist as markdown, in a "documentation" branch in the repository - commit to a "published" branch. We need to agree how to handle the code changes. But this doesn't handle the shared content bit across dataset/service/summary pages.

A bit more complex: use "read the docs" - Jo think this can handle common text blocks. May be more tricky 

To do: work through the page hierarchy (web) and decide which ones move. 
Action: Peter to upload the 'web' picture & initiate discussion.
Action: Jo put up a starter document on our change / publish process

Issue #12: Peter to tweak diagram; Jo to suggest words.
Issue #29: some discussion & progress

Scotland has a well used planning data system, called "uniform" from IDOX. It would be good to get them involved / aware. Simon will sow seeds on data standards as requirements in the planning system.

## 2021-07-16
Present: Peter Parslow, Sean Gaffney, Jo Cook
Apologies: James Reid, Edd Lewis

Agreed to rename the project's "For closure" column to clarify the role it plays in comparison to GitHub "closed" status.

BlueStar, AGI's web support team, have requested payment for changes; AGI Council will be discussing this on Tuesday 20th, as part of a wider concern that their current contract does not support sufficient flexibility of the website. After that we will know more. One possibility would be to host GEMINI content off site (e.g. on GitHub), but it is part of a wider question. Raise an issue for this - the overall management of GEMINI pages - to provide a space to track the conversation.

issue #25: close, open a new issue on the use cases of ISO 19139 metadata for e.g. feature instances (& the questions of multiple hierarchyLevels in one file).

issue #12: we feel the diagram is incomplete. Peter to propose a fuller one

issue #28: we agreed changes to a number of things that are wrong with the description of this element (Domain, Guidance, Comments, description of encoding example). Move to "To implement".

## 2021-07-01
Present: Peter Parslow, James Reid, James Passmore, 
Apologies: Jo Cook, John Tate

Peter explained the use he'd made of the "For closure" column (sent to AGI, waiting for them to publish) and the new "bundle" tag (i.e. where the fix should be bundled into a release, e.g. because it would require software change. We agreed to rename this to "release", and introduce a "immediate" tag for issues that can be implemented immediately.

We reviewed the discussion & agreed the implementation for #18, #19, #28, #57, #60, all of which can be implemented for immediate release. 

We discussed #3 and consider it can be closed with no change; action Sean (as initiator) to confirm (or say why not)

We discussed #12 and actioned James to draft a flow chart & Peter to ask how that could be emebedded.

We discussed #16 inconclusively.

Peter to book fortnightly meetings at this time (3pm Thursdays).

## 2021-06-08
Present: Peter Parslow, Sean Gaffney, Jo Cook, James Reid, Edd Lewis
Apologies: 

* issues pending closure - two closed issues were removed from the project
* issues pending release
#31 proposed new page: not consistent between "UK GEMINI" and "GEMINI". Should 
* issues for review:
#25 - Jo to look, and Sean to look at MEDIN Schematron (for interest)
Others resolved & moved to "to implement"

Note we have 1 in "for review", 6 in "to implement" (one of which should wait for a bundled release), 2 in "pending release", awaiting the next five.

Further discussion on #27

## 2021-06-02
Present: Peter Parslow, James Reid, Edd Lewis 
Apologies: Sean Gaffney, Jo Cook, James Passmore

* we confirmed the changes for three issues, meaning that Peter has two HTML & one 'tracked changes' document to send to AGI's web team. These are in the "Pending release" column of the project. Note: this will result in the GEMINI 2.3 version date moving to 'now', and relevant entries shall be made in the change log.
* we agreed to close two issues with no change (there are for now in the "For closure" column of the project)
* we agreed solutions to two other issues, which are now in the "to implement" column. Peter to make the changes & release them with the others
* we briefly discussed one other, but could not proceed (assigned now to Jo)
* we discussed another and moved it back from "for review" to "under discussion".
* we'll meet again next week. Peter to book, from the preferences on the Doodle poll

## 2021-05-18
Present: Peter Parslow, Sean Gaffney, James Reid, Jo Cook, James Passmore, Edd Lewis

Apologies: Rob Walker

This was our first meeting using the GitHub repository to drive the agenda. Peter introduced the columns in the project board, which have cards to describe what they are for. We agreed that not all resolved issues need to wait for a release, and that https://github.com/agiorguk/gemini/issues/9 is a good example (so Peter was right to publish it & close the issue).

* We will use meetings to agree resolutions that appear to have emerged in comments; these issues will be in the "For review" column.
* We will use meetings to agree that an implementation does in fact close an issue; at that point, a closed issue will be removed from the project.
* Our process & policy will emerge over the next few months through working on some issues. We will document discussion on versioning & release rules at https://github.com/agiorguk/gemini/issues/27 and create a document from it at some time.
* we agreed that it had been right to resolve, publish, and close one issue; we agreed the solution to two others; discussed one other (without agreeing the solution), and raised a new one.
* we should be able to create a change log for a release (or perhaps even between releases?) automatically from GitHub; needs some investigation
* our rule for deciding when to release will emerge from experience
* @Peter to issue a Doodle poll for a next meeting in the first few days of June

## 2021-03-25
Present: Peter Parslow, Sean Gaffney, James Reid, Jo Cook, Rob Walker

We looked at the two repositories and discussed our way of working. We will try to work in GitHub and have (roughly) monthly meetings to actually decide whether a 'solution' is the solution. That is, between meetings, we can put an issue in the status "for review", but only set it "agreed" at a meeting.

"Agreed" means that we know what we want to change, but someone has to go & do it. At that point, we'll assign the issue to someone to implement the change - offline, pending release.

Next meeting: 3pm (BST) 18th May

Action: Peter to reverse the "Non-breaking" label, i.e. remove it & add a "Breaking" label to the others
Action: Peter to document what the labels mean (in the Readme)
Action: Peter to create status ("can ban") columns, and assign the open actions to them. Probable statuses: new, in progress, for review, agreed
