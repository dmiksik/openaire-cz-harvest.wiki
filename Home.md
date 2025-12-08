CZ-related records harvested using [OpenAire API](https://graph.openaire.eu/docs/) and processed by two "pipelines": Claude and ChatGPT (all code by those two LLMs).

Two parameters were used for the API requests:
* `countryCode=CZ`, "The country code for the country associated with the research product", see the [docs](https://graph.openaire.eu/docs/apis/graph-api/searching-entities/filtering-search-results?_highlight=countrycode#research-products)
* `type=dataset`, see the [docs](https://api.openaire.eu/vocabularies/dnet:result_typologies/dataset)
  
No time restriction was applied.

## Results 
### Data
* [ChatGPT](https://github.com/dmiksik/openaire-cz-harvest/tree/main/openaire_cz_data/chatgpt)
    * `cz_datasets_countryCZ.jsonl.gz` - all harvested records
    * `cz_datasets_countryCZ_non_doi_pids.jsonl` - records with non-DOI PIDs
* [Claude](https://github.com/dmiksik/openaire-cz-harvest/tree/main/openaire_cz_data/claude)
    * `openaire_cz_dataset_20251207_142716.json.gz` - all harvested records in JSON
    * `openaire_cz_dataset_20251207_142716.csv` - all harvested records in CSV
    * `non_doi_pids.json` - records with non-DOI PIDs
  
### Overview tables
* [ChatGPT](https://github.com/dmiksik/openaire-cz-harvest/blob/main/openaire_cz_data/chatgpt/non_doi_records_table.md)
* [Claude](https://github.com/dmiksik/openaire-cz-harvest/blob/main/openaire_cz_data/claude/non_doi_records_table.md)