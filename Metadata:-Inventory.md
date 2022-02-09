## Data Migration Mappings

* [Sierra to FOLIO Instance Mapping from Index Data](https://docs.google.com/spreadsheets/d/1zW8Z4dry6uYd1gmcsWGoVVDHKwqLQrKef-tF_XtczCI/edit#gid=1350847289)
* [Sierra to FOLIO Holding and Item Mapping from Index Data](https://docs.google.com/spreadsheets/d/1x-yT87CUJpNErJvbZ0lWREl1CghvyFOfA7jRZzyzBOw/edit#gid=1936558381)
* [Sierra to FOLIO Item Type, Item Status, Bib Type Mapping](https://docs.google.com/spreadsheets/d/1mvbuoJtqABP5Bu_RL-sQNM2q24fovA8Q3WYin4dSKj8/edit#gid=478939982)
* [Sierra to FOLIO Locations, Service Points Mapping](https://docs.google.com/spreadsheets/d/1MMGloxcRGcvQ6EpY9tvu8Gi-pOTYmzGZklEqp2_WQMg/edit#gid=0)

| Item Status in FOLIO |
| --- |
Aged to lost
Available
Awaiting delivery
Awaiting pickup
Checked out
Claimed returned
Declared lost
In process
In process (non-requestable)
In transit
Intellectual item
Long missing
Lost and paid
Missing
On order
Order closed
Paged
Restricted
Unavailable
Unknown
Withdrawn

## FAQs

* Why are the bib numbers different between FOLIO and Sierra?
  * Check Digits. Sierra uses Check Digits as an internal validation of bib numbers [III Docs](https://knowledge.exlibrisgroup.com/Alma/Implementation_and_Migration/Migration_Guides_and_Tutorials/Extracting_Records_from_Millennium_and_Sierra_(III)_for_Migration_to_Alma). We are stripping the check digit from `hrid` during migration since it will cause a problem matching Sierra's holdings records, which contain no check digit.