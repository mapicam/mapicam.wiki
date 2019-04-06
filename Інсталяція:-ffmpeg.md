**ffmpeg** - процес інсталяції під Windows-10

завантаж "FFMPEG" [https://www.ffmpeg.org](https://www.ffmpeg.org) (або з дзеркала https://ffmpeg.zeranoe.com/builds)

![image](https://user-images.githubusercontent.com/1027826/55669530-0c2fde80-5881-11e9-88d2-d5a8b333d3ec.png)

натисни на зелену кнопку

![image](https://user-images.githubusercontent.com/1027826/55669549-41d4c780-5881-11e9-9509-ccac4ef6cfd3.png)

https://www.ffmpeg.org/download.html#build-windows

потім обираємо свою платформу, для нас це Windows

![image](https://user-images.githubusercontent.com/1027826/55669603-1acac580-5882-11e9-93a1-08712c5fa427.png)

тиснемо на **Windows Builds** переходимо на https://ffmpeg.zeranoe.com/builds/

обираємо версію і завантажуємо.

![image](https://user-images.githubusercontent.com/1027826/55669674-e9062e80-5882-11e9-941c-82e19fd539c1.png)


розпакуй архів в тимчасову папку і скопіюй щоб розташування виглядало так "**c:\ffmpeg\bin\ffmpeg.exe**"

(бажано щоб розташування файла було в конкретно цьому місці, бо скрипти які вже написані, посилаються саме на нього)

натисни на клавіатурі комбінацію клавіш <Windows>+<R>

в полі введи `cmd` і натисни <Enter>


* RUN "cmd" as Admin:
* setx /M PATH "c:\ffmpeg\bin;%PATH%"
* RUN this file (MapiCamRun.cmd)
* for collect photo --> RUN camera *.LNK 




