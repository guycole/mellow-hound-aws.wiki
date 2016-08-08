* An observation is a geo_loc and zero to many BLE, cellular and wifi observations

Column | Data Type | Key | Note
-------|-----------|-----|-----
id | bigint | PK | primary row key, autoincrement
installation_id | bigint || join w/installation
sortie_id | bigint || stub
network_name | varchar(48) || cell network name
network_operator | varchar(48) || cell network operator