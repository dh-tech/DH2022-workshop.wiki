# Walkthrough Notes

## Ingest data into Blazegraph

- Login to [JupytherHub](https://c101-053.cloud.gwdg.de/)
- Create folder and upload notebooks and data: https://github.com/dh-tech/DH2022-workshop/tree/main/notebooks/ingest
- Open `recogito-json-annotations-to-blazegraph.ipynb`
- Rename `anno_named_graph_uri` in cell 2
- _Run all cells_
- Open `process-person-annotations.ipynb`
- Adjust in cell 3 `anno_named_graph_uri` to match uri from previous notebook
- _Run all cells_
- Open `recogito-csv-relations-to-blazegraph.ipynb`
- Adjust in cell 3 `anno_named_graph_uri` to match uri from previous notebook
- _Run all cells_

All data should now be in Blazegraph. 