# Our Plans

Data Curator is funded by the Queensland Government. Releases v0.1.0 to v0.8.0 created a base product that was delivered in December 2017.

With a support agreement in place, the code will be signed and tagged v1.0.0. The support agreement will address issues in the [support milestone](https://github.com/ODIQueensland/data-curator/milestone/15) that have been labelled [approved](https://github.com/ODIQueensland/data-curator/issues?utf8=✓&q=+is%3Aissue+label%3Astatus%3AApproved+). 

Issues that may be addressed in the next series of sprints leading up to v2.0.0 are held in the [v1.x.x](https://github.com/ODIQueensland/data-curator/milestone/14) milestone. These will be allocated across releases v1.1.0 to v1.9.0 early in 2018. v2.0.0 is expected to be complete in mid-2018.

Issues we don't plan to address are in the [backlog](https://github.com/ODIQueensland/data-curator/issues?q=is%3Aissue+milestone%3ABacklog). Contributions to address these issues are very welcome

# Sequencing

Some thoughts on ordering the work.

## 0.9.0 (Support?)
### Fix bugs that cause incorrect application behaviour

- [263](https://github.com/ODIQueensland/data-curator/issues/263) Column properties not updated immediately after Guess Column Properties
- [298](https://github.com/ODIQueensland/data-curator/issues/298) Delete column does not delete column properties correctly
- [189](https://github.com/ODIQueensland/data-curator/issues/189) Next / Prev Column arrows don't recognise a column has been added

### Fix bugs that can create an invalid data package (with comma separated value file)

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
- [321](https://github.com/ODIQueensland/data-curator/issues/321) Error message styling in Package Properties
- [317](https://github.com/ODIQueensland/data-curator/issues/317) Side and Bottom panel should push (not cover) main content 
- [129](https://github.com/ODIQueensland/data-curator/issues/129) Make Description box in Column Properties larger

## v1.0.0 Sign Application (Support)

- [365](https://github.com/ODIQueensland/data-curator/issues/365) Update dependencies 
- [274](https://github.com/ODIQueensland/data-curator/issues/274) Windows 
- [111](https://github.com/ODIQueensland/data-curator/issues/111) macOS

## v1.1.0 Set Preferences

Add new properties that are set in Preferences (CSV Dialect, Contributor): 

- [282](https://github.com/ODIQueensland/data-curator/issues/282) CSV Dialect support for header and delimiter in Table Properties
- [218](https://github.com/ODIQueensland/data-curator/issues/218) TSV file in exported Data Package should have correct format and CSV Dialect
- [324](https://github.com/ODIQueensland/data-curator/issues/324) add Contributor properties to Data Package
- [202](https://github.com/ODIQueensland/data-curator/issues/202) Set Preferences

## v1.2.0 Display Validation Errors

- [275](https://github.com/ODIQueensland/data-curator/issues/275) Highlight validation errors
- [279](https://github.com/ODIQueensland/data-curator/issues/279) 
- [280](https://github.com/ODIQueensland/data-curator/issues/280) 

## v1.3.0  Increase unit test coverage

- [283](https://github.com/ODIQueensland/data-curator/issues/283)

## v1.4.0  Create Enum Constraint from Column

- [204](https://github.com/ODIQueensland/data-curator/issues/204)

## v1.5.0  Create lookup table from column

- [205](https://github.com/ODIQueensland/data-curator/issues/205)

## v1.6.0  Foreign Keys across data packages

- [277](https://github.com/ODIQueensland/data-curator/issues/277)

## v1.7.0  CKAN Integration

Dependent on https://github.com/frictionlessdata/ckanext-datapackager/issues/63

- [3](https://github.com/ODIQueensland/data-curator/issues/3)
- [284](https://github.com/ODIQueensland/data-curator/issues/284) Open datapackage.json

## v1.8.0  Check for updates

Do late as changes coming to Electron

- [201](https://github.com/ODIQueensland/data-curator/issues/201)

## v1.9.0  Support Frictionless Data specification better

- [109](https://github.com/ODIQueensland/data-curator/issues/109) Boolean Values
- [110](https://github.com/ODIQueensland/data-curator/issues/110) Bare Number
- [92](https://github.com/ODIQueensland/data-curator/issues/92) File name should match resource name
- Missing values at field level - possible changes in specification

## Other candidate releases

### Import Column Properties

- [206](https://github.com/ODIQueensland/data-curator/issues/206) Import Column Properties.  

### Validate Column  
 
- [276](https://github.com/ODIQueensland/data-curator/issues/276) Validate Column 

### Miscellaneous 

- [285](https://github.com/ODIQueensland/data-curator/issues/285) Open file from Finder/Explorer in Data Curator by default
- [304](https://github.com/ODIQueensland/data-curator/issues/304) Open datapackage.zip bug
- [351](https://github.com/ODIQueensland/data-curator/issues/351) refine panel transitions

## Suggest move to backlog / support 

- [203](https://github.com/ODIQueensland/data-curator/issues/202) Set Preferences from file
- [316](https://github.com/ODIQueensland/data-curator/issues/316) On Opening a file, set Table Property name
- [154](https://github.com/ODIQueensland/data-curator/issues/154) Toggle Headers and Sort (or remove sort feature)
- [318](https://github.com/ODIQueensland/data-curator/issues/318) Latin character support
- [126](https://github.com/ODIQueensland/data-curator/issues/126) Invoke About Data Curator when app minimised causes 

User interface refinements:

- [326](https://github.com/ODIQueensland/data-curator/issues/326) 
- [67](https://github.com/ODIQueensland/data-curator/issues/67) 
- [105](https://github.com/ODIQueensland/data-curator/issues/105) Move cursor to constrain value input on selecting constraint
- [273](https://github.com/ODIQueensland/data-curator/issues/273) 
- [220](https://github.com/ODIQueensland/data-curator/issues/220) 
- [132](https://github.com/ODIQueensland/data-curator/issues/132) 
- [328](https://github.com/ODIQueensland/data-curator/issues/328) 
- [134](https://github.com/ODIQueensland/data-curator/issues/134)
- [310](https://github.com/ODIQueensland/data-curator/issues/310)

Quit and Close refinements
- [68](https://github.com/ODIQueensland/data-curator/issues/68) 
- [117](https://github.com/ODIQueensland/data-curator/issues/117) 
- [116](https://github.com/ODIQueensland/data-curator/issues/116) 
- [119](https://github.com/ODIQueensland/data-curator/issues/119)   
 
Display Validation errors:

- [281](https://github.com/ODIQueensland/data-curator/issues/281) 
- [278](https://github.com/ODIQueensland/data-curator/issues/278) 
