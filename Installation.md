## CIL Image Viewer installation

1. cd $YOUR_GIT_FOLDER

2. git clone https://github.com/CRBS/CIL_Image_Viewer.git

3. Make your CIL_Image_Viewer as the DocumentRoot in the Apache httpd.conf

4. Edit application/config/config.php

5. Create your own cil_annotation_service_config.json

Example:
```
{
  "cil_annotation_pgsql_db":"host=*** port=5432 dbname=cil_image_annotation_db user=*** password=****",
  "users":[
  	{
  		"username":"***",
  		"password":"****",
  		"salt": "*****"
  	}
  ]
}

```

6. Create your PostgreSQL database 
```
CREATE DATABASE cil_image_annotation_db
  WITH OWNER = ccdbd_dev
       ENCODING = 'UTF8'
       TABLESPACE = pg_default
       LC_COLLATE = 'en_US.UTF-8'
       LC_CTYPE = 'en_US.UTF-8'
       CONNECTION LIMIT = -1;

```