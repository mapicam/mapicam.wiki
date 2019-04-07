# MapiCamFixDateTimeBackVue.cmd

Залежності: 
* exiftool
* python
* ping

Виправлення дати/часу файла, на момент роблення фото, а не час його копіювання. З прошивкою цієї дати у всі можливі параметри.

***

DownloadThis - ExifTool 
https://www.sno.phy.queensu.ca/~phil/exiftool/

ReadThis:
http://www.belursus.info/soft/i.php?c=exiftool
DateTimeOriginal | CreateDate | ModifyDate
 
COMMAHD FOR COMPAS: 
-gpsdestbearing=270 -gpsdestbearingref=true 

Mapillary Compass
http://u88.n24.queensu.ca/exiftool/forum/index.php/topic,4462.msg21255.html#msg21255
exiftool -gpsimgdirection+=315 *.jpg
 
https://forum.mapillary.com/t/for-those-with-lineageos-snap-camera/1051
exiftool '-gpsimgdirection<${gpsimgdirection;$_=($_+90)%360}' *.jpg

https://www.openstreetmap.org/user/Blackbird27/diary/38702


***



