http://localhost/image_annotation_service/geodata/CIL_2/0

http://localhost/Image_annotation_service/imageinfo/CCDB_23

curl -XPOST http://localhost/CIL-Storage-RS/index.php/image_annotation_service/geodata/CIL_2/0 -d 'test1234'

http://localhost/CIL-Storage-RS/index.php/image_annotation_service/geodata_exists/CIL_2/0

http://localhost/CIL-Storage-RS/index.php/image_annotation_service/geodata/CIL_2/0

curl -XPOST http://localhost/CIL-Storage-RS/index.php/image_annotation_service/geometadata/CIL_2/0/61 -d 'test'


http://localhost/CIL-Storage-RS/index.php/image_annotation_service/geometadata_exists/CIL_2/0/61


curl -XPOST http://localhost/CIL-Storage-RS/index.php/image_annotation_service/geometadata/CIL_2/0/61 -d 'test222'


curl -XPOST http://localhost/CIL-Storage-RS/index.php/image_annotation_service/geometadata/CIL_2/0/-48.458352--2.8125--80.297927--130.078125 -d 'test 777'