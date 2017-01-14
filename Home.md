@echo off
setlocal enabledelayedexpansion

:: для получения chat_id использовать @BotFather https://api.telegram.org/bot<Bot_token>/getUpdates

set "perenos=%%0A"
set varString=
set "fileSend=C:\Users\podrezenko-da\Downloads\readFromFileCMD\forBot\out.txt"

for /f "tokens=*" %%A in (%fileSend%) do set "varString=!varString!%%A!perenos!"
set "varString=!varString: =%%20!"
:: echo %varString%

chcp 65001
start https://api.telegram.org/bot{token}/sendMessage?chat_id={chatid}&^^^text=%varString%
::"C:\Program Files\Internet Explorer\IEXPLORE.EXE" "https://api.telegram.org/bot{token}/sendMessage?chat_id={chatid}&^^^text=%varString%"
cls
