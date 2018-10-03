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
> Type: ``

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
