**ffmpeg** - процес інсталяції під Windows-10

завантаж "FFMPEG" [https://www.ffmpeg.org](https://www.ffmpeg.org) (або з дзеркала https://ffmpeg.zeranoe.com/builds)

![image](https://user-images.githubusercontent.com/1027826/55669530-0c2fde80-5881-11e9-88d2-d5a8b333d3ec.png)

натисни на зелену кнопку

![image](https://user-images.githubusercontent.com/1027826/55669549-41d4c780-5881-11e9-9509-ccac4ef6cfd3.png)

https://www.ffmpeg.org/download.html#build-windows

потім обираємо свою платформу, для нас це Windows

![image](https://user-images.githubusercontent.com/1027826/55669603-1acac580-5882-11e9-93a1-08712c5fa427.png)

тиснемо на **Windows Builds** переходимо на https://ffmpeg.zeranoe.com/builds/

обираємо версію і завантажуємо...

![image](https://user-images.githubusercontent.com/1027826/55669674-e9062e80-5882-11e9-941c-82e19fd539c1.png)

...в тимчасову папку

![image](https://user-images.githubusercontent.com/1027826/55669720-70ec3880-5883-11e9-87e2-a848e15607b4.png)

після завантаження....

![image](https://user-images.githubusercontent.com/1027826/55669745-d0e2df00-5883-11e9-9401-6fdb6df20297.png)

натискаємо на іконці завантажуваного файла ПКМ (ПравуКнопкуМишки), і обираємо перегляд файла в папці

![image](https://user-images.githubusercontent.com/1027826/55669788-1bfcf200-5884-11e9-93cc-8a42a70634c4.png)

розпаковуємо в тимчасову папку (в системі вже має бути встановлений архіватор. Наприклад WinRAR, можна скористатись лінком https://rarlab.com/download.htm для його завантаження).

![image](https://user-images.githubusercontent.com/1027826/55669813-8e6dd200-5884-11e9-85cb-8fb7b3453701.png)

![image](https://user-images.githubusercontent.com/1027826/55669921-bdd10e80-5885-11e9-8121-3189f3c32141.png)

розпакуй архів в тимчасову папку, потім створи на диску С: папку **ffmpeg** 

![image](https://user-images.githubusercontent.com/1027826/55669946-3637cf80-5886-11e9-88a2-8dfcbd4d5d3e.png)

скопіюй вміст тимчасової папки

![image](https://user-images.githubusercontent.com/1027826/55670007-5caa3a80-5887-11e9-979f-be5abfcf17c0.png)

щоб розташування виглядало так "**c:\ffmpeg\bin\ffmpeg.exe**"

(бажано щоб розташування файла було в конкретно цьому місці, бо скрипти які вже написані, посилаються саме на нього)

***

Після закінчення інсталяції, треба в реєстр прописати шлях до **ffmpeg**

для цього натисни `Пуск >> Система Windows >> Командний рядок >> Більше >> У режимі Адміністратора`
![image](https://user-images.githubusercontent.com/1027826/55670192-1c988700-588a-11e9-9529-cd2a21f821e4.png)

![image](https://user-images.githubusercontent.com/1027826/55670252-d55ec600-588a-11e9-8589-d6d09f68888b.png)

після чого відкриється вікно **cmd**

![image](https://user-images.githubusercontent.com/1027826/55670291-4605e280-588b-11e9-9dc8-14ba5258aeff.png)

де треба виконати команду

`setx /M PATH "c:\ffmpeg\bin;%PATH%"`

![image](https://user-images.githubusercontent.com/1027826/55670310-764d8100-588b-11e9-84f0-e65a315ff22d.png)

після вдалого її виконання `SUCCESS: Specified value was saved` - вікно можна закрити

**ЦЕ ВСЕ, ffmpeg заінстальовано!** 