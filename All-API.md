Following a complete list of the application routing:

### `activate_user`
> _User activation link_<br />
> _**Note: only admin can activate users**_<br />
> 
> URI: https://www.cropontology.org/activate_user<br />
> Environment: web page<br />
> Type: `GET`

### `add-attribute`
> _Add an attribute to a specific Ontology term_<br />
> 
> URI: https://www.cropontology.org/add-attribute<br />
> Environment: form<br />
> Type: `POST`

### `add-comment`
> _Add a comment to an Ontology_<br />
> 
> URI: https://www.cropontology.org/add-comment<br />
> Environment: form<br />
> Type: `POST`

### `add-ontology`
> _Add an Ontology_<br />
> 
> URI: https://www.cropontology.org/add-ontology<br />
> Environment: web page<br />
> Type: `GET`|`POST`

### `add-parent`
> NOT AVAILABLE FOR THIS VERSION<br />
> 
> URI: https://www.cropontology.org/add-parent<br />
> Environment: <br />
> Type: `GET`

### `admin`
> NOT AVAILABLE FOR THIS VERSION<br />
> 
> URI: https://www.cropontology.org/admin<br />
> Environment: web page<br />
> Type: `GET`

### `agtrials`
> _List all agronomic trials_<br />
> 
> URI: https://www.cropontology.org/agtrials<br />
> Environment: web page<br />
> Type: `GET`

### `annotation-tool`
> _Display a page with the Annotation Tool_<br />
>
> URI: https://www.cropontology.org/video-tutorials<br />
> Environment: web page<br />
> Type: `GET`

### `api`
> _List all API that allow to programmatically retrieve and interact with Ontology data_<br />
> 
> URI: https://www.cropontology.org/api<br />
> Environment: web page<br />
> Type: `GET`

### `attribute-redirect`
> _Redirect to previous page with a message_<br />
> 
> URI: https://www.cropontology.org/attribute-redirect<br />
> Environment: feature<br />
> Type: `GET`<br />
> Usage: internal

### `attribute-upload-url`
> _Generate an upload URL_<br />
> 
> URI: https://www.cropontology.org/attribute-upload-url<br />
> Environment: web page<br />
> Type: `GET`<br />
> Usage: internal

### `attribute-upload`
> _Internal endpoint to upload Ontologies_<br />
> 
> URI: https://www.cropontology.org/attribute-upload<br />
> Environment: web page<br />
> Type: `POST`<br />
> Usage: internal

### `backup`
> _List all collected data for a given "kind"_<br />
> 
> URI: https://www.cropontology.org/backup?kind= [`ontology`, `term`, etc...]<br />
> Environment: interactive JSON<br />
> Type: `GET`

### `create-term`
> _Index a given `jsonTerm` in the Datastore_<br />
> 
> URI: https://www.cropontology.org/create-term<br />
> Environment: feature<br />
> Type: `POST`<br />
> Usage: internal

### `csv-download`
> _Convert and prompt to download a given `csvString`_<br />
> 
> URI: https://www.cropontology.org/csv-download<br />
> Environment: web page<br />
> Type: `POST`

### `curruser-ontologies`
> _Report all Ontologies related to the current user or to a given `user_key`._<br />
> 
> URI: https://www.cropontology.org/curruser-ontologies<br />
> Environment: JSON<br />
> Type: `GET`

### `default-list`
> _Display all data related to a given `ontologyId`_<br />
> 
> URI: https://www.cropontology.org/default-list<br />
> Environment: interactive JSON<br />
> Type: `GET`

### `delete_user`
> _Delete a given `userId`_<br />
> _**Note: only admin can delete users**_<br />
> 
> URI: https://www.cropontology.org/delete_user<br />
> Environment: feature<br />
> Type: `POST`

### `delete-ontology`
> _Delete a given `ontologyId`_<br />
> _**Note: only admin can delete Ontologies**_<br />
> 
> URI: https://www.cropontology.org/delete-ontology<br />
> Environment: feature<br />
> Type: `POST`

### `dump`
> _Get all term in a given `offset`_<br />
> 
> URI: https://www.cropontology.org/dump<br />
> Environment: JSON<br />
> Type: `GET`

### `edit_profile`
> _Edit a user profile_<br />
> 
> URI: https://www.cropontology.org/edit_profile<br />
> Environment: feature<br />
> Type: `POST`<br />
> Usage: internal

### `edit-ontology`
> _Edit an Ontology_<br />
> 
> URI: https://www.cropontology.org/edit-ontology<br />
> Environment: web page<br />
> Type: `GET`|`POST`

### `edit-profile`
> _Save user profile data_<br />
> 
> URI: https://www.cropontology.org/edit-profile<br />
> Environment: feature<br />
> Type: `POST`

### `excel-template-upload`
> _Upload data using an Excel template_<br />
> 
> URI: https://www.cropontology.org/excel-template-upload<br />
> Environment: web page<br />
> Type: `GET`|`POST`

### `excel-upload-url`
> _Generate an URL to upload data with an Excel template_<br />
> 
> URI: https://www.cropontology.org/excel-upload-url<br />
> Environment: web page<br />
> Type: `GET`

### `feedback`
> _Display an interactive page to share feedback_<br />
> 
> URI: https://www.cropontology.org/feedback<br />
> Environment: web page<br />
> Type: `GET`

### `forgot-password`
> _Display a form page to reset password_<br />
> 
> URI: https://www.cropontology.org/forgot-password<br />
> Environment: web page<br />
> Type: `GET`

### `get-attributes/(.*)`
> _Display all attributes of a given `termId`_<br />
> 
> URI: https://www.cropontology.org/get-attributes/(.*)<br />
> Environment: JSON<br />
> Type: `GET`

### `get-attributes/([^/]*)/jsonrdf`
> _Display all attributes of a given `termId` in JSON+RDF schema_<br />
> 
> URI: https://www.cropontology.org/get-attributes/([^/]*)/jsonrdf<br />
> Environment: JSON<br />
> Type: `GET`

### `get-categories`
> _List all categories_<br />
> 
> URI: https://www.cropontology.org/get-categories<br />
> Environment: JSON<br />
> Type: `GET`

### `get-children/(.*)`
> _Get all children related to a given `termId_<br />
> 
> URI: https://www.cropontology.org/get-children/(.*)<br />
> Environment: JSON<br />
> Type: `GET`

### `get-comments-onto`
> _Get all the comments published on a given Ontology ID_<br />
> 
> URI: https://www.cropontology.org/get-comments-onto<br />
> Environment: JSON<br />
> Type: `GET`

### `get-comments`
> _Get all comments on a given `termId`_<br />
>
> URI: https://www.cropontology.org/get-comments<br />
> Environment: JSON<br />
> Type: `GET`

### `get-ontologies`
> _Get all Ontologies_<br />
>
> URI: https://www.cropontology.org/get-ontologies<br />
> Environment: JSON<br />
> Type: `GET`

### `get-ontology-id`
> _Get the Ontology ID of a given Ontology name_<br />
>
> URI: https://www.cropontology.org/get-ontology-id<br />
> Environment: JSON<br />
> Type: `GET`

### `get-ontology-roots/([^/]*)`
> _Get all Ontology root data of a given Ontology ID_<br />
>
> URI: https://www.cropontology.org/get-ontology-roots/([^/]*)<br />
> Environment: JSON<br />
> Type: `GET`

### `get-ontology/([^/]*)`
> _Get all Ontology data of a given Ontology ID_<br />
>
> URI: https://www.cropontology.org/get-ontology/([^/]*)<br />
> Environment: JSON<br />
> Type: `GET`

### `get-term-parents/(.*)`
> _Get all term relations of a given term ID_<br />
>
> URI: https://www.cropontology.org/get-term-parents/(.*)<br />
> Environment: JSON<br />
> Type: `GET`

### `get-term`
> _Get all term data of a given term ID_<br />
>
> URI: https://www.cropontology.org/get-term<br />
> Environment: JSON<br />
> Type: `GET`

### `get-terms-by-property`
> _Get all terms with a given `property`_<br />
>
> URI: https://www.cropontology.org/get-terms-by-property<br />
> Environment: JSON<br />
> Type: `GET`

### `get-variables`
> _Get all variables of a given Ontology ID_<br />
>
> URI: https://www.cropontology.org/video-tutorials<br />
> Environment: JSON<br />
> Type: `GET`

### `help`
> _Display a help page_<br />
>
> URI: https://www.cropontology.org/help<br />
> Environment: web page<br />
> Type: `GET`

### `httpget`
> NOT AVAILABLE FOR THIS VERSION<br />
>
> URI: https://www.cropontology.org/httpget<br />
> Environment: web page<br />
> Type: ``

### `ibfieldbook`
> _Get all terms filtered by `ibfieldbook`_<br />
>
> URI: https://www.cropontology.org/ibfieldbook<br />
> Environment: JSON<br />
> Type: `GET`

### `latest`
> _Display all latest inserted terms_<br />
>
> URI: https://www.cropontology.org/latest<br />
> Environment: GET: JSON - POST: feature<br />
> Type: `GET`|`POST`

### `login`
> _GET: display logged user data<br />POST: login a user_<br />
>
> URI: https://www.cropontology.org/login<br />
> Environment: web page<br />
> Type: `GET`|`POST`

### `logout`
> _Log-out a current logged user_<br />
>
> URI: https://www.cropontology.org/logout<br />
> Environment: JSON<br />
> Type: `GET`

### `memcache-clear`
> _Clear the memcache_<br />
>
> URI: https://www.cropontology.org/memcache-clear<br />
> Environment: feature<br />
> Type: `POST`

### `metadata`
> _Display a metadata page in YAML format_<br />
>
> URI: https://www.cropontology.org/ontos_stats<br />
> Environment: YAML<br />
> Type: `GET`

### `next-id`
> _Get the next Ontology ID of a given `ontology_id`_<br />
>
> URI: https://www.cropontology.org/next-id<br />
> Environment: web page<br />
> Type: `GET`

### `obo-to-json`
> NOT AVAILABLE FOR THIS VERSION<br />
>
> URI: https://www.cropontology.org/obo-to-json<br />
> Environment: web page<br />
> Type: ``

### `obo-upload-url`
> Display the URL to upload an OBO file_<br />
>
> URI: https://www.cropontology.org/obo-upload-url<br />
> Environment: feature<br />
> Type: `GET`

### `obo-upload`
> _Upload an OBO file_<br />
>
> URI: https://www.cropontology.org/obo-upload<br />
> Environment: feature<br />
> Type: `POST`

### `obo/([^/]*)`
> _Prompt to download an OBO file of a given Ontology ID_<br />
>
> URI: https://www.cropontology.org/obo/([^/]*)<br />
> Environment: feature<br />
> Type: `GET`

### `ontologies`
> _Get all Ontologies ordered by name ASC_<br />
>
> URI: https://www.cropontology.org/ontologies<br />
> Environment: JSON<br />
> Type: `GET`

### `ontology(?:/([^/]*)(?:/([^/]*)(?:/([^/]*))?)?)?`
> _Display an Ontology page_<br />
>
> URI: https://www.cropontology.org/ontology(?:/([^/]*)(?:/([^/]*)(?:/([^/]*))?)?)?<br />
> Environment: web page<br />
> Type: `HEAD`|`GET`

### `ontos_stats`
> _Generate statistics about all indexed data_<br />
>
> URI: https://www.cropontology.org/ontos_stats<br />
> Environment: JSON<br />
> Type: `GET`

### `primary`
> _Set a given term IDs to primary_<br />
>
> URI: https://www.cropontology.org/primary<br />
> Environment: feature<br />
> Type: `GET`

### `rdf/([^/]*)`
> _Display the RDF version of a given term ID_<br />
>
> URI: https://www.cropontology.org/rdf/([^/]*)<br />
> Environment: RDF<br />
> Type: `GET`

### `rdf/([^/]*)/(.*)`
> _Redirect to `/rdf/term ID`_<br />
>
> URI: https://www.cropontology.org/rdf/([^/]*)/(.*)<br />
> Environment: feature<br />
> Type: `GET`

### `rebuild-search-index`
> _Rebuild a search index_<br />
>
> URI: https://www.cropontology.org/rebuild-search-index<br />
> Environment: feature<br />
> Type: `GET`

### `register`
> _Register an user_<br />
>
> URI: https://www.cropontology.org/register<br />
> Environment: feature<br />
> Type: `POST`

### `remove-attribute`
> _Remove an attribute from an Ontology_<br />
>
> URI: https://www.cropontology.org/remove-attribute<br />
> Environment: web page<br />
> Type: `POST`

### `report`
> _GET: Prompt to download a CSV file of a given Ontology ID<br />POST: Display all given Ontology ID as HTML table_<br />
>
> URI: https://www.cropontology.org/report<br />
> Environment: feature|web page<br />
> Type: `GET`|`POST`

### `reset-password`
> _GET: Display a page that allow current user to reset his password.<br />POST: Do the password reset_<br />
>
> URI: https://www.cropontology.org/reset-password<br />
> Environment: web page|feature<br />
> Type: `GET`|`POST`

### `search`
> _Perform a search with a given `q` string_<br />
>
> URI: https://www.cropontology.org/search<br />
> Environment: JSON<br />
> Type: `GET`

### `serve`
> _Display the OBO (plain/text) version of the Ontology by a given `blob-key`_<br />
>
> URI: https://www.cropontology.org/serve<br />
> Environment: feature<br />
> Type: `GET`

### `serve/([^/]*)`
> _Prompt to download an OBO file of a given `blobKeyString`_<br />
>
> URI: https://www.cropontology.org/serve/([^/]*)<br />
> Environment: web page<br />
> Type: `HEAD`|`GET`

### `terms/([^/]*)/(.*)`
> _Permalink: Jump to term description of a given term ID and description_<br />
>
> URI: https://www.cropontology.org/terms/([^/]*)/(.*)<br />
> Environment: web page<br />
> Type: `GET`

### `user-ontologies`
> _Get all uploaded Ontologies by a given `userid`_<br />
>
> URI: https://www.cropontology.org/user-ontologies<br />
> Environment: JSON<br />
> Type: `GET`

### `users_admin`
> _GET: allow to manage admin users.<br />POST: Get all admin users_<br />
>
> URI: https://www.cropontology.org/users_admin<br />
> Environment: web page|JSON<br />
> Type: `GET`|`POST`

### `users`
> _Get all users_<br />
>
> URI: https://www.cropontology.org/users<br />
> Environment: JSON<br />
> Type: `GET`

### `users/([a-zA-Z0-9_]+)`
> _Get data of a given user ID_<br />
>
> URI: https://www.cropontology.org/users/([a-zA-Z0-9_]+)<br />
> Environment: JSON<br />
> Type: `GET`

### `video-tutorials`
> _Display a page with all video-tutorials_<br />
>
> URI: https://www.cropontology.org/video-tutorials<br />
> Environment: web page<br />
> Type: `GET`
