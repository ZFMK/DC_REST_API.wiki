Welcome to the DC_REST_API wiki!

## Concepts

* REST API to get, insert, update, delete data into DiversityCollection database of the DWB
* use JSON as data format for all requests
* JSON data for get, insert, update should reflect database structure as far as possible
* get, update, and delete requests require the submission of either the according IDs in the tables (e. g. CollectionSpecimenID, SpecimenPartID) or the RowGUID of the table
* All requests handle multiple datasets at once. So the the data format expects an array of datasets or IDs.


## Examples

DELETE datasets:

