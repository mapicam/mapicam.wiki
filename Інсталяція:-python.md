for Windows-10 
download and install "python2"

https://www.python.org

https://www.python.org/downloads/windows/

install to "C:\Python27\python.exe"

RUN "cmd" as Admin:

setx /M PATH "C:\Python27\;%PATH%"

ORIGANAL: https://www.openstreetmap.org/user/Blackbird27/diary/38702

# Налаштування середовища Python для роботи зі скриптами Mapillary Tools 

Передумовою даного кроку є установлене та правильно налаштоване середовище програмування Python, в нашому випадку нам потрібен Python версії 2, крайній реліз можна завантажити тут:

https://www.python.org/downloads/windows/

Як правильно налаштувати Python можна прочитати тут англійською. 

Далі нам будуть потрібні скрипти Mapillary Tools, завантажити їх можна з GitHub тут:

http://www.howtogeek.com/197947/how-to-install-python-on-windows/

Архів бажано розпакувати на диску С в теку Документи користувача, так як диск С є робочим середовищем для Python.

Не зовсім повна та коректна стаття про те як запускати скрипти на Python для Mapillary знаходиться тут:
* https://github.com/mapillary/mapillary_tools/archive/master.zip
* https://github.com/mapillary/mapillary_tools
* https://tools.mapillary.com/binary/win/mapillary_tools.exe

Далі для правильної роботи скриптів Mapillary Tools, попередньо доведеться встановити декілька бібліотек/пакунків через pip (Менеджер встановлення пакунків), а саме:
 
exifread – встановлюється через pip.

gpxpy – встановлюється через pip.

PIL – встановлюється через pip.

piexif

pyexiv2 – встановлюється через встановлювач Windows в залежності від версії системи x32 або x64.

----------------------------------

    cmd
    cd C:\Python27\Scripts\ 
    python -m pip install --upgrade pip
    pip install exifread
    pip install gpxpy 
    pip install Pillow
    pip install piexif
    install pyexiv2
    REM :: Could not find a version that satisfies the requirement pyexiv2 (from versions: )
    REM :: No matching distribution found for pyexiv2
    pip install python-dateutil
    pip install python-dateutil --upgrade
    pip install pytz --upgrade

REM ----------------------------------
REM Якщо все пройшло без помилок то середовище Python тепер готове до роботи зі скриптами Mapillary Tools.
REM :: ===================================
REM Розрахунок напрямку зйомки зображення з допомогою скриптів Python
REM Спочатку хочу сказати, що Mapillary Tools містить багато скриптів для обробки зображень 
REM та для завантаження на сервіс Mapillary, в тому числі і скрипт для прив’язки зображень до GPS координат, 
REM проте деякі з них не працюють або працюють неправильно, 
REM про що автор скриптів і написав у коментарях даних скриптів. 
REM Так наприклад мені не вдалося прив’язати зображення до GPS координат, 
REM тому я і описав два простіших способи раніше у статті. 
REM Але скрипт для визначення напряму зйомки шляхом інтерполяції в моєму випадку працює 
REM і швидко задає напрям зйомки фото у градусах базуючись на координатах наступного знімка в серії time-lapse. 
REM Отже, перейдемо до встановлення напрямку зйомки. 
REM На даному етапі у нас є тека зі знімками, які уже мають координати та часові мітки, 
REM тому все що нам потрібно це вказати шлях до скрипта, шлях до теки зі знімками та зміщення камери відносно напряму руху. 
REM Якщо камера напрямлена в напрямку руху, то зміщення буде “0” 
REM Скрипти знаходяться в папці python завантаженого раніше архіву Mapillary Tools. 
REM В моєму випадку шлях до скрипта “interpolate_direction.py”, ("interpolation.py") який нам потрібен наступний: 
REM "D:\mapicam_tools\mapillary_tools-master\mapillary_tools\interpolation.py"
REM Шлях до теки зі знімками наступний: 
REM "D:\mapicam_img\20190101\A" 
REM Далі запускаємо командний рядок та вводимо наступне: 
REM python "D:\mapicam_tools\mapillary_tools-master\mapillary_tools\interpolation.py" "D:\mapicam_img\20190101\A" 0

