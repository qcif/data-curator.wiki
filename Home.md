# Our Plans

Data Curator is funded by the Queensland Government. Releases v0.1.0 to v0.8.0 created a base product that was delivered in December 2017.

With a support agreement in place, the code will be signed and tagged v1.0.0. The support agreement will address issues in the [support milestone](https://github.com/ODIQueensland/data-curator/milestone/15) that have been labelled [approved](https://github.com/ODIQueensland/data-curator/issues?utf8=✓&q=+is%3Aissue+label%3Astatus%3AApproved+). 

Issues that may be addressed in the next series of sprints leading up to v2.0.0 are held in the [v1.x.x](https://github.com/ODIQueensland/data-curator/milestone/14) milestone. These will be allocated across releases v1.1.0 to v1.9.0 early in 2018. v2.0.0 is expected to be complete in mid-2018.

Issues we don't plan to address are in the [backlog](https://github.com/ODIQueensland/data-curator/issues?q=is%3Aissue+milestone%3ABacklog). Contributions to address these issues are very welcome

## Sequencing

Some thoughts on ordering the work.

### 1. Fix bugs that cause incorrect application behaviour

- [263](https://github.com/ODIQueensland/data-curator/issues/263) Column properties not updated immediately after Guess Column Properties
- [298](https://github.com/ODIQueensland/data-curator/issues/298) Delete column does not delete column properties correctly
- [189](https://github.com/ODIQueensland/data-curator/issues/189) Next / Prev Column arrows don't recognise a column has been added
- [321](https://github.com/ODIQueensland/data-curator/issues/321)

### 2. Fix bugs that can create an invalid data package (with comma separated value file)

Unable to correctly enter properties: 
- [108](https://github.com/ODIQueensland/data-curator/issues/108) Enable entry of pattern format values for date/time types
- [325](https://github.com/ODIQueensland/data-curator/issues/325) Unable to remove Primary Key

Properties not validated: 

- [314](https://github.com/ODIQueensland/data-curator/issues/314) Validate RDF Type property as a URI
- [320](https://github.com/ODIQueensland/data-curator/issues/320) Validate Source properties
- [258](https://github.com/ODIQueensland/data-curator/issues/258) Validate that Constraints have associated values

Properties not exported correctly:

- [301](https://github.com/ODIQueensland/data-curator/issues/301) null Foreign key properties written to datapackage.json
- [209](https://github.com/ODIQueensland/data-curator/issues/209) null Sources properties written to datapackage.json
- [141](https://github.com/ODIQueensland/data-curator/issues/141) Missing values written incorrectly to datapackage.json 

Data validation not correct:

- [311](https://github.com/ODIQueensland/data-curator/issues/311) Unique constraint is not validated
- [272](https://github.com/ODIQueensland/data-curator/issues/272) Primary Key is unique is not validated
- [302](https://github.com/ODIQueensland/data-curator/issues/302) Foreign key relationship is not validated

Fix user interface for v1.0.0
- [321](https://github.com/ODIQueensland/data-curator/issues/321) Side and Bottom panel should push (not cover) main content 
- [317](https://github.com/ODIQueensland/data-curator/issues/317) Error message styling in Package Properties

### 3. Sign Application v1.0.0

- [365](https://github.com/ODIQueensland/data-curator/issues/365) Update dependencies 
- [274](https://github.com/ODIQueensland/data-curator/issues/274) Windows 
- [111](https://github.com/ODIQueensland/data-curator/issues/111) macOS

### 4. Set Preferences

Add new properties that are set in Preferences (CSV Dialect, Contributor): 

- [282](https://github.com/ODIQueensland/data-curator/issues/282) CSV Dialect support for header and delimiter in Table Properties
- [218](https://github.com/ODIQueensland/data-curator/issues/218) TSV file in exported Data Package should have correct format and CSV Dialect
- [324](https://github.com/ODIQueensland/data-curator/issues/324) add Contributor properties to Data Package

Set Preferences: 

- [202](https://github.com/ODIQueensland/data-curator/issues/202) Set Preferences

### 5. Validation

- [275](https://github.com/ODIQueensland/data-curator/issues/275) Highlight validation errors
- [279](https://github.com/ODIQueensland/data-curator/issues/279) 
- [280](https://github.com/ODIQueensland/data-curator/issues/280) 

### 6. 

### 7.

- [277](https://github.com/ODIQueensland/data-curator/issues/277)
- [276](https://github.com/ODIQueensland/data-curator/issues/276)
- [206](https://github.com/ODIQueensland/data-curator/issues/206)
- [201](https://github.com/ODIQueensland/data-curator/issues/201)
- [204](https://github.com/ODIQueensland/data-curator/issues/204)
- [205](https://github.com/ODIQueensland/data-curator/issues/205)

- [3](https://github.com/ODIQueensland/data-curator/issues/3)

### 5. Support Frictionless Data specification better

- [109](https://github.com/ODIQueensland/data-curator/issues/109) Boolean Values
- [110](https://github.com/ODIQueensland/data-curator/issues/110) Bare Number
- [92](https://github.com/ODIQueensland/data-curator/issues/92) File name should match resource name
- Do late due to possible changes in specification

### 6. Improve user interface

- [351](https://github.com/ODIQueensland/data-curator/issues/351) 

- [](https://github.com/ODIQueensland/data-curator/issues/)

## Defer implementation to late in project due to coming changes 

- [141](https://github.com/ODIQueensland/data-curator/issues/141) Only one missing value tested in validation
- [201](https://github.com/ODIQueensland/data-curator/issues/201) Check for updates
- [3](https://github.com/ODIQueensland/data-curator/issues/3) Publish to CKAN

## Dependencies 

- do 324 before 202 because contributors in set preferences
- do 282, 218 before 202 Because CSV dialect set in preferences 
- Do 202 before 203
- Do 204 before 205