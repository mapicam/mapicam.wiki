лінки на інші ресурси проекту:
* https://t.me/osmUA
* https://t.me/MapillaryUkraine
* https://t.me/MapillaryUkraineChat
* https://t.me/joinchat/BYnnNRYLZdfub5u4MMvsRQ (MapiCam Chat)
* https://github.com/mapicam/mapicam/wiki


ВІКІ в процесі наповення

будуть створені розділи в яких опишуться всі уточнення по кожному з файлів/функцій


***
# BlackVue
(описую процес і послідовність дій)
* BlackVue: конфігурація 
* BlackVue: зйомка
* перенос відео на компютер
* ОПЦІОНАЛЬНО: створення списку усіх відео [1]-[**BlackVue-Record-ListFileMP4.cmd**]
* ОПЦІОНАЛЬНО: склейка усіх відео в одне [2]-[**BlackVue-Record-Concat.cmd**]
* генерація з відео .JPG (фотографій) 10fps [3a]-[**MapiCamVideo2PhotoBlackVue-0.1.cmd**]
* генерація з відео .GPX (файлів координат) [3b]-[**MapiCamVideo2PhotoBlackVue-0.1.cmd**]
* копіювання всіх .GPX в окрему папку [3c]-[**MapiCamVideo2PhotoBlackVue-0.1.cmd**]
* склейка всіх .GPX (які в окремій папці) в один файл [4]-[**BlackVue-MergeGPX.cmd**] (потрібен `gpsbabel`)
* перенос всіх .JPG (фотографій) в окрему папку [5]-[**BBlackVue-MoveJPG.cmd**]
* корекція часу .JPG (фотографій) [6]-[**MapiCamFixDateTimeBackVue.cmd**]
* прошивка .JPG координатами []-
* видалення зайвих та невалідних фото []-
* заливка на сервер []-