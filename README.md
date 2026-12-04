# openrefine-extension-columns

## About

This repo holds an Open Refine extension which simplifies how users can interact with common biodiversity informatics services.

## Features

A new entry in the column header drop-down called "Add domain-specific columns". This opens a new pane which allows the users to select a JSON API endpoint and a standard transformation that extracts single values from the JSON returned from the service. These are used to populate a new column.

We can use this to add columns like the family name of the first team member in the recordedby string, without having to manage the storage and parsing of the Bionomia JSON.  

## Installation

Requires OpenRefine 3.8.x or 3.9.x. The extension is frontend-only, so there is nothing to build.

1. Find your OpenRefine workspace directory (on Windows `%APPDATA%\OpenRefine`, on macOS `~/Library/Application Support/OpenRefine`, on Linux `~/.local/share/openrefine`).
2. Create `extensions/domain-columns/` inside it and copy this repo's `module/` folder there, giving `extensions/domain-columns/module/MOD-INF/...`.
3. Restart OpenRefine.

## Usage

1. Open a project and click the drop-down on the column you want to use as input (e.g. an IPNI ID or `recordedBy` column).
2. Choose **Add domain-specific columns...**.
3. Pick a service and a transformation, check the new column name, and click **OK**.

Behind the scenes the extension queues three standard OpenRefine operations: fetch the URL into a temporary column, extract the value with GREL, and remove the temporary column. All three appear in the Undo/Redo history. Only rows matching the current facets are processed. Tick **Keep raw JSON column** to keep the fetched JSON (as `<new column>_json`) instead of removing it. Tick **Edit GREL expressions** to change the endpoint or extraction for a single run.

## Configuration

Services and transformations are defined in [module/config/services.json](module/config/services.json). To add a transformation, add an entry to a service's `transformations` list. This one is illustrative only: the IPNI DOI field name hasn't been confirmed.

```json
{
  "id": "doi",
  "name": "DOI",
  "description": "Optional help text",
  "endpoint": "'https://ipni.org/api/1/n/'+value",
  "extraction": "parseJson(value)['doi']",
  "defaultColumnName": "doi",
  "httpHeaders": [{ "name": "User-Agent", "value": "my-agent" }]
}
```

`endpoint` is a GREL expression that turns the cell `value` into a URL. `extraction` is a GREL expression that receives the JSON response as `value`. `httpHeaders` is optional. The dialog reloads the file each time it opens, so a page refresh is enough to see changes.

## Examples

These are presented in Open Refine GREL and may need conversion to the appropriate language for the extension.

Assuming the cell value for each cell in the row is stored in a variable called "value"

### IPNI 

#### BHL link

Endpoint: 'https://ipni.org/api/1/n/'+value
GREL extraction fragment: parseJson(value)['bhlLink'] 

#### DOI

TBC

### Bionomia

#### First recordedby team member's family name

Endpoint: 'https://api.bionomia.net/parse.json?names='+escape(value,'url')
GREL extraction fragment: parseJson(value)[0]['parsed'][0]['family']
