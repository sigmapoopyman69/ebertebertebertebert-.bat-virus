@echo off
:loop
echo ebertebertebertebertebert... forever > ebertebertebertebert.txt
start "" notepad ebertebertebertebertebert.txt
timeout /t 1 >nul
goto loop
