* Install DVF, go to `Extend` and enable a suitable data source (eg. `dvf_csv`).
* Then visit `Manage fields` for the entity type you want to add the
  visualisation to eg `/admin/structure/types/manage/page/fields`
* Click `Add field` and select either `Visualisation URL` or
  `Visualisation File` depending on if the data source will be local or remote,
  provide a name for the field and save.
* If using `Visualisation File` (requires a data source module like `dvf_ckan` or `dvf_csv`)
  * Select the `Visualisation source` (CSV or JSON)
  * Ensure the allowed file extension matches the source
  * All other defaults should be suitable
* Save settings.