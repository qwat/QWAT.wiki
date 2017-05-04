This page shows changes since last general meeting (every 4 months). 

# Roadmap 




## Versions released:

### 1.2.6 fix history audited views
fixes audit triggers that were not affected to all necessary views

### 1.2.5 Historization
Add scale field to qwat_od.printmap
Cascade on delete for referenced objects (subscribers, meters)
Fix qwat_od.part inheritance foreign key
3nids released this on 27 Mar 

### 1.2.2 New history audit system
@haubourg haubourg released this on 27 Mar 
New history audit system. That evolution allows to use qgis plugin "pg_history_audit_viewer" to be able to search and restore old versions of features.
For this, native history audit functions were fixed and extended to be able to audit views (most qwat edits are made through views)



# Detailed Change log : 



_Note: Only the more significant issues are listed here.  Raw lists can be queried in github queries using the the following links:_

> [Raw list of closed issues in QWAT](https://github.com/qwat/QWAT/issues?utf8=%E2%9C%93&q=in%3Abody%20closed%3A%222017-03-15%20..%202017-05-08%22%20)

> [Raw list of closed issues in qwat data model](https://github.com/qwat/qwat-data-model/issues?utf8=%E2%9C%93&q=in%3Abody%20closed%3A%222017-03-15%20..%202017-05-08%22%20) 

> [Raw list of created issues in QWAT](https://github.com/qwat/QWAT/issues?utf8=%E2%9C%93&q=in%3Abody%20created%3A%222017-03-15%20..%202017-05-08%22%20)

> [Raw list of created issues in Data Model](https://github.com/qwat/qwat-data-model/issues?utf8=%E2%9C%93&q=in%3Abody%20created%3A%222017-03-15%20..%202017-05-08%22%20)


## Closed Feature requests [13]

> Project Management proposal - use Huboard 

> [Infrastructure] Outsource Delta test and upgrade module #166 

> [Infrastructure] Cleanup update scripts #144

> [Infrastructure] add an empty DDL dump to data-sample #178 

> [Infrastructure] Windows installer #123 & refactor init script #86

> [Infrastructure] Unit tests for data model #118 

> [DBModel] Add SQL methods to revert changes ( undo history feature) #116 

> [DBModel] Default sets of values for attributes #92  

> [DBModel] printmap add scale field #156

> [QWATDesktopClient] GUI for history of changes and revert actions #117 

> [QGIS] : Node editing tool as freehand tool ( aka "click-click") 
work funded by QWAT and implemented by Martin Dobias (here)[https://github.com/qgis/QGIS/commit/e73a52bb3547d7d331f12b967dc99123ccbf28a7]

> [QGIS] :  python init script does not seem to be loaded when switching row in attribute table #180 
Not replicated

> [QGIS]: CAD DWG/DXF import and editing #127 


## New feature requests [4]

> [DBModel] Add material on installation parts  (accepted)

> [DBModel] Add status for pipes ? #184 (rejected)

> [DBModel][QWATDesktopClient]  add a way to store links to pictures ? #182 

> [DBModel] Mutualise value lists for better interoperability #177

> [DBModel] Add network routing functions #171

## Closed issues [4]

Most meaningful issues:

> [DBModel] pipe table is not audited #179 

> [DBModel] fix part inheritance [#163](https://github.com/qwat/qwat-data-model/pull/163)

> [DBModel] Deleting data use case issues #174 

> [DBModel] qwat data sample backup contains unreferenced installation part type 1 #171 



## Newly created issues [4]

> [DBModel]: Add material on installation parts (accepted) #170

> [DBModel] Add status for pipes (rejected) #184

> [QGIS]: Move selection to the top QGIS 2.18.X (tracking on QGIS) #187

> [QGIS]: Bugs when use the widget "reference value" with the 2 or more filters and the active option "Chain filters" # 186


