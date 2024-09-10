Welcome to the DC_REST_API wiki!

## Concepts

* REST API to get, insert, update, delete data into DiversityCollection database of the DWB
* use JSON as data format for all requests
* JSON data for insert, update should reflect database structure as far as possible
* get, update, and delete requests require the submission of either the according IDs in the tables (e. g. CollectionSpecimenID, SpecimenPartID) or the RowGUID of the table
* All requests handle multiple datasets at once. So the the data format expects an array of datasets or IDs.


## Examples

### Get token for database authentication. The token could then be used for all subsequent requests:

	curl -k -X POST "https://localhost/dc_rest_api/login" \
	-H "Content-Type: application/json" -H "Accept: application/json" \
	-d '{
		"username": "testuser",
		"password": "*******"
	}' \
	| json_pp

returns:

	{
	   "projects" : [
	      "DiversityWorkbench"
	   ],
	   "roles" : [
	      "CollectionManager",
	      "DataManager",
	      "Editor",
	      "StorageManager",
	      "User"
	   ],
	   "token" : "b9cxiRFwhFOUOzmdoOKO5ukGyWcl6g8hSnblSiyTPhN-QU-E0MxJVwiWbkE4qsL1c"
	}


### Read datasets:

	curl -k -X GET "https://localhost/dc_rest_api/specimens?token=b9cxiRFwhFOUOzmdoOKO5ukGyWcl6g8hSnblSiyTPhN-QU-E0MxJVwiWbkE4qsL1c" \
	-H "Content-Type: application/json" -H "Accept: application/json" \
	-d '{
		"CollectionSpecimenIDs": [
			862,
			863
		]
	}'

or with RowGUIDs

	curl -k -X GET "https://localhost/dc_rest_api/specimens?token=b9cxiRFwhFOUOzmdoOKO5ukGyWcl6g8hSnblSiyTPhN-QU-E0MxJVwiWbkE4qsL1c" \
	-H "Content-Type: application/json" -H "Accept: application/json" \
	-d '{
		"RowGUIDs": [
			"49FD423E-F36B-1410-9186-00FFFFFFFFFF",
			"4BFD423E-F36B-1410-9186-00FFFFFFFFFF"
		]
	}'
or with token in submitted json

	curl -k -X GET "https://localhost/dc_rest_api/specimens" \
	-H "Content-Type: application/json" -H "Accept: application/json" \
	-d '{
		"CollectionSpecimenIDs": [
			862,
			863
		],
		"token": "b9cxiRFwhFOUOzmdoOKO5ukGyWcl6g8hSnblSiyTPhN-QU-E0MxJVwiWbkE4qsL1c"
	}'


### Delete datasets:

	curl -k -X DELETE "https://localhost/dc_rest_api/specimens?token=b9cxiRFwhFOUOzmdoOKO5ukGyWcl6g8hSnblSiyTPhN-QU-E0MxJVwiWbkE4qsL1c" \
	-H "Content-Type: application/json" -H "Accept: application/json" \
	-d '{
		"CollectionSpecimenIDs": [
			862,
			863
		]
	}'

or with RowGUIDs

	curl -k -X DELETE "https://localhost/dc_rest_api/specimens?token=b9cxiRFwhFOUOzmdoOKO5ukGyWcl6g8hSnblSiyTPhN-QU-E0MxJVwiWbkE4qsL1c" \
	-H "Content-Type: application/json" -H "Accept: application/json" \
	-d '{
		"RowGUIDs": [
			"49FD423E-F36B-1410-9186-00FFFFFFFFFF",
			"4BFD423E-F36B-1410-9186-00FFFFFFFFFF"
		]
	}'

or with token in submitted json

	curl -k -X DELETE "https://localhost/dc_rest_api/specimens" \
	-H "Content-Type: application/json" -H "Accept: application/json" \
	-d '{
		"RowGUIDs": [
			"49FD423E-F36B-1410-9186-00FFFFFFFFFF",
			"4BFD423E-F36B-1410-9186-00FFFFFFFFFF"
		],
		"token": "b9cxiRFwhFOUOzmdoOKO5ukGyWcl6g8hSnblSiyTPhN-QU-E0MxJVwiWbkE4qsL1c"
	}'
