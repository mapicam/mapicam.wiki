**ffmpeg** - процес інсталяції під Windows-10

завантаж "FFMPEG" [https://www.ffmpeg.org](https://www.ffmpeg.org) (або з дзеркала https://ffmpeg.zeranoe.com/builds)

розпакуй архів в тимчасову папку і скопіюй щоб розташування виглядало так "**c:\ffmpeg\bin\ffmpeg.exe**"

(бажано щоб розташування файла було в конкретно цьому місці, бо скрипти які вже написані, посилаються саме на нього)

натисни на клавіатурі комбінацію клавіш <Windows>+<R>

в полі введи `cmd` і натисни <Enter>


* RUN "cmd" as Admin:
* setx /M PATH "c:\ffmpeg\bin;%PATH%"
* RUN this file (MapiCamRun.cmd)
* for collect photo --> RUN camera *.LNK 




