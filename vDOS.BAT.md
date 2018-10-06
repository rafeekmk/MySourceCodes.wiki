
<pre>
@echo off
REM ---------------------------------------------------------------------------
REM Assumed that the folder where vDOS available is in c:\mf\utils\vDOS
REM This batch file itself is saved in c:\mf\utils as vDOS.BAT
REM ---------------------------------------------------------------------------
c:
cd\mf\utils

echo use c: c:\ > autoexec.txt
echo use d: d:\ >> autoexec.txt
rem echo use f: f:\ >> autoexec.txt

echo mouse=ON >> config.txt

echo path c:\mf\utils >> autoexec.txt

start c:\mf\utils\vdos\vdos.exe
</pre>