# Our Plans

Data Curator is funded by the Queensland Government. Releases v0.1.0 to v0.8.0 created a base product that was delivered in December 2017.

With a support agreement in place, the code will be signed and tagged v1.0.0. The support agreement will address issues  labelled [support](https://github.com/ODIQueensland/data-curator/issues?q=is%3Aissue+is%3Aopen+label%3ASupport) and [approved](https://github.com/ODIQueensland/data-curator/issues?utf8=✓&q=+is%3Aissue+label%3Astatus%3AApproved+). 

Issues that may be addressed in the next series of sprints leading up to v2.0.0 are held in the [v1.x.x](https://github.com/ODIQueensland/data-curator/milestone/14) milestone. These will be allocated across releases v1.1.0 to v1.9.0 early in 2018. v2.0.0 is expected to be complete in mid-2018.

Issues we don't plan to address are in the [backlog](https://github.com/ODIQueensland/data-curator/issues?q=is%3Aissue+milestone%3ABacklog). Contributions to address these issues are very welcome

# Sequencing

Some thoughts on ordering releases. Note:

- effort has not been estimated so some releases may be too big or small
- two releases have external dependencies :warning: and if these cannot be coordinated then [other release candidates](#other-release-candidates) may be considered
- the answers to some [questions](https://github.com/ODIQueensland/data-curator/issues?utf8=✓&q=is%3Aopen+is%3Aissue+label%3Af%3AQuestion+) may influence scope

## 0.9.0 :bug: (funded out of v2)
### Fix bugs that cause incorrect application behaviour  

- [ ] [263](https://github.com/ODIQueensland/data-curator/issues/263) Column properties not updated immediately after Guess Column Properties
- [ ] [298](https://github.com/ODIQueensland/data-curator/issues/298) Delete column does not delete column properties correctly
- [ ] [189](https://github.com/ODIQueensland/data-curator/issues/189) Next / Prev Column arrows don't recognise a column has been added

### Fix bugs that can create an invalid data package
When these bugs are fixed, valid data packages will be produced for comma separated value files. CSV dialect support is required for tab and semi-colon separated files

Properties not exported correctly:

- [ ] [141](https://github.com/ODIQueensland/data-curator/issues/141) Missing values written incorrectly to datapackage.json 
- [ ] [301](https://github.com/ODIQueensland/data-curator/issues/301) null Foreign key properties written to datapackage.json
- [ ] [209](https://github.com/ODIQueensland/data-curator/issues/209) null Sources properties written to datapackage.json

Unable to correctly enter or remove properties: 
- [ ] [108](https://github.com/ODIQueensland/data-curator/issues/108) Enable entry of pattern format values for date/time types
- [ ] [325](https://github.com/ODIQueensland/data-curator/issues/325) Unable to remove Primary Key

Properties not validated: 

- [ ] [258](https://github.com/ODIQueensland/data-curator/issues/258) Validate that Constraints have associated values
- [ ] [314](https://github.com/ODIQueensland/data-curator/issues/314) Validate RDF Type property as a URI
- [ ] [320](https://github.com/ODIQueensland/data-curator/issues/320) Validate Source properties

Data validation not correct:

- [ ] [311](https://github.com/ODIQueensland/data-curator/issues/311) Unique constraint is not validated. (Could be a tableschema.js shortcoming)
- [ ] [272](https://github.com/ODIQueensland/data-curator/issues/272) Primary Key is unique is not validated
- [ ] [302](https://github.com/ODIQueensland/data-curator/issues/302) Foreign key relationship is not validated

### Fix user interface for v1.0.0  

- [ ] [321](https://github.com/ODIQueensland/data-curator/issues/321) Error message styling in Package Properties
- [ ] [317](https://github.com/ODIQueensland/data-curator/issues/317) Side and Bottom panel should push (not cover) main content 
- [ ] [129](https://github.com/ODIQueensland/data-curator/issues/129) Make Description box in Column Properties larger
- [ ] [327](https://github.com/ODIQueensland/data-curator/issues/327) READY - Header Row Shortcut
- [ ] [323](https://github.com/ODIQueensland/data-curator/issues/323) READY - Column Property Styling
- [ ] [268](https://github.com/ODIQueensland/data-curator/issues/268) READY - About menu appears twice


##  v1.0.0 Sign Application (support) :key:

- [ ] [365](https://github.com/ODIQueensland/data-curator/issues/365) Update dependencies (especially TableSchema.js and DataPacakge.js)
- [ ] [274](https://github.com/ODIQueensland/data-curator/issues/274) Windows 
- [ ] [111](https://github.com/ODIQueensland/data-curator/issues/111) macOS

## v1.1.0 Display Validation Errors :sparkles:

- [ ] [275](https://github.com/ODIQueensland/data-curator/issues/275) Highlight validation errors
- [ ] ~~[279](https://github.com/ODIQueensland/data-curator/issues/279) Resizable bottom panel~~
- [ ] [280](https://github.com/ODIQueensland/data-curator/issues/280) Link error message to cell

## v1.2.0 Set Preferences and CSV Dialects  :sparkles:

Add new properties that are set in Preferences (CSV Dialect, Contributor): 

- [ ] [282](https://github.com/ODIQueensland/data-curator/issues/282) CSV Dialect support for header and delimiter in Table Properties
- [ ] [218](https://github.com/ODIQueensland/data-curator/issues/218) TSV file in exported Data Package should have correct format and CSV Dialect
- [ ] [324](https://github.com/ODIQueensland/data-curator/issues/324) add Contributor properties to Data Package
- [ ] [202](https://github.com/ODIQueensland/data-curator/issues/202) Set Preferences

Consider other properties that will simplify uploading to CKAN:

- [ ] CKAN API key for session 
- [ ] [see Data Packager #59](https://github.com/frictionlessdata/ckanext-datapackager/issues/59) resolution for properties below:
  - Sources: 
    - `"title" : "organisation name"`   
    - `"email" : "opendata@example.com"` 
  - Contributors (author):
    - `"title": "organisation name"`
    -  `"email": "opendata@example.com"`
    - `"path": "https://example.com"`
    - `"role": "author"`
  - Contributors (maintainer):
    - `"title": "organisation name"`
    - `"email": "opendata@example.com"`
    - `"path": "https://example.com"`
    - `"role": "maintainer"`

## v1.3.0 Increase unit test coverage :white_check_mark:

- [ ] [283](https://github.com/ODIQueensland/data-curator/issues/283) Increase unit test coverage
- [ ] one end-to-end test

## v1.4.0 Create Enum Constraint from Column :sparkles:

- [ ] [204](https://github.com/ODIQueensland/data-curator/issues/204) Create Enum Constraint from Column

## v1.5.0 Create lookup table from column :sparkles:

- [ ] [205](https://github.com/ODIQueensland/data-curator/issues/205) Create lookup table from column

## v1.6.0 Validate Foreign Keys across data packages :sparkles: :warning:

Dependent on changes to tableschema.js 

- [ ] [277](https://github.com/ODIQueensland/data-curator/issues/277) Validate Foreign Keys across data packages

and in preparation for downloading data packages from CKAN 

- [ ] [284](https://github.com/ODIQueensland/data-curator/issues/284) Open datapackage.json. 

## v1.7.0 CKAN Integration :sparkles: :warning:

Dependent on [ckanext-datapackager](https://github.com/frictionlessdata/ckanext-datapackager/issues/63) changes. 

- [ ] [3](https://github.com/ODIQueensland/data-curator/issues/3) CKAN Integration
- [ ] [370](https://github.com/ODIQueensland/data-curator/issues/370) Generate bytes entry for table properties
- [ ] support `bytes`, ~~`keywords`~~ to simplify upload to data.qld.gov.au
- [ ] ~~support other properties in specification `image`, `created`, `homepage`~~
- [ ] limit data package `name` to 2-100 characters to match the CKAN constraint
- see https://hackmd.io/s/rkYHnQYQf

This will require data.qld.gov.au to install the following CKAN extensions:

- [Data Packager](https://github.com/frictionlessdata/ckanext-datapackager)
- [Validator](https://github.com/frictionlessdata/ckanext-validation)
  - [Scheming](https://github.com/ckan/ckanext-scheming) and CKAN Schema for data package properties
  - update CKAN to 2.7 or install [ckanext-rq](https://github.com/ckan/ckanext-rq) for async validation

See also: 

- [Gitter](https://gitter.im/frictionlessdata/chat?at=5a4ea3530cef4fed2ebeed58) request for guidance
- [CKAN](https://ckan.org/2017/12/15/call-for-contributions-ckanext-datapackager-extension/) call for contributions

##  v1.8.0 Check for updates :sparkles: 

Do late as changes are coming to Electron

- [ ] [201](https://github.com/ODIQueensland/data-curator/issues/201) Check for updates

## v1.9.0 Support Frictionless Data specification better :sparkles:

Note some leniency in standards implementation discussed at https://github.com/frictionlessdata/implementations/issues/26  

- [ ] [109](https://github.com/ODIQueensland/data-curator/issues/109) Boolean - trueValues, falseValues
- [ ] [110](https://github.com/ODIQueensland/data-curator/issues/110) Integer - bareNumber
- [ ] [374](https://github.com/ODIQueensland/data-curator/issues/374) Number- decimalChar, groupChar, bareNumber
- [ ] [92](https://github.com/ODIQueensland/data-curator/issues/92) File name should match resource name
- [ ] Missing values at field level - possible changes in specification. See https://github.com/frictionlessdata/specs/issues/551

## v2.0.0 :key:  🏁 

- [ ] acceptance tests passed
- [ ] code signed

## Other release candidates

### Validate Column  
 
- [ ] [276](https://github.com/ODIQueensland/data-curator/issues/276) Validate Column 

### Misc

- [ ] saving session or datapackage.json (WIP)
- [ ] performance
- [ ] find and replace 

### User Interface 

- [ ] [285](https://github.com/ODIQueensland/data-curator/issues/285) Open file from Finder/Explorer in Data Curator by default
- [ ] [304](https://github.com/ODIQueensland/data-curator/issues/304) Open datapackage.zip bug
- [ ] [351](https://github.com/ODIQueensland/data-curator/issues/351) refine panel transitions
- [ ] [310](https://github.com/ODIQueensland/data-curator/issues/310) Unhelpful Export error message
- [ ] [105](https://github.com/ODIQueensland/data-curator/issues/105) Move cursor to constrain value input on selecting constraint
- [ ] [326](https://github.com/ODIQueensland/data-curator/issues/326) Change user interface for license(s)
- [ ] [220](https://github.com/ODIQueensland/data-curator/issues/220) Previous Column Property tooltip not displayed
- [ ] [132](https://github.com/ODIQueensland/data-curator/issues/132) Make on-screen Product Name "Data Curator" 
- [ ] [134](https://github.com/ODIQueensland/data-curator/issues/134) Guess Column Properties behaviour 
- [ ] [273](https://github.com/ODIQueensland/data-curator/issues/273) Add Menu Item for Next Tab and Previous Tab 
- [ ] [67](https://github.com/ODIQueensland/data-curator/issues/67) Add Menu Item for Close Tab

### Import Column Properties

- [ ] [206](https://github.com/ODIQueensland/data-curator/issues/206) Import Column Properties.  

## Suggest move to [backlog](https://github.com/ODIQueensland/data-curator/issues?q=is%3Aopen+is%3Aissue+milestone%3ABacklog) or [support](https://github.com/ODIQueensland/data-curator/issues?q=is%3Aopen+is%3Aissue+milestone%3Asupport)
 
- [ ] [318](https://github.com/ODIQueensland/data-curator/issues/318) Latin character support
- [ ] [316](https://github.com/ODIQueensland/data-curator/issues/316) On Opening a file, set Table Property name
- [ ] [154](https://github.com/ODIQueensland/data-curator/issues/154) Toggle Headers and Sort (or remove sort feature)
- [ ] [203](https://github.com/ODIQueensland/data-curator/issues/202) Set Preferences from file
- [ ] [126](https://github.com/ODIQueensland/data-curator/issues/126) Invoke About Data Curator when app minimised causes error

### Quit and Close refinements
- [ ] [68](https://github.com/ODIQueensland/data-curator/issues/68) Close Tab doesn't warn that changes are unsaved
- [ ] [117](https://github.com/ODIQueensland/data-curator/issues/117) Quit (some work unsaved) behaviour doesn't match acceptance test
- [ ] [116](https://github.com/ODIQueensland/data-curator/issues/116) Quit (all work saved) behaviour doesn't match acceptance test
- [ ] [119](https://github.com/ODIQueensland/data-curator/issues/119) Close Window specification  
 
### Display Validation errors:

- [ ] [281](https://github.com/ODIQueensland/data-curator/issues/281) Download error list
- [ ] [278](https://github.com/ODIQueensland/data-curator/issues/278) Display total number of errors found 