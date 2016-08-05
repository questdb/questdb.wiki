# Getting started with standalone QuestDB

Download latest binary here. Unzip into new directory.

On Linux or OSX
```bash
tar xvfz binary.tar.gz
cd questdb
./questdb.sh start
```
On Windows

1. Unpack tar.gz to `c:\questdb`
2. Start `cmd.exe` and
```
c:
cd c:\questdb
questdb.exe
```
QuestDB will have created `qdbroot` directory unpacked web site there.

Navigate your Web browser to `http://localhost:9000/index.html`

You should be greeted by this screen.

<screenshot>

Navigate to file import screen and drag any delimited file into browser window. QuestDB will attempt to recognise file format and upload it right away if format is supported.

Supported formats are CSV,TAB and PIPE (|) delimited files. Columns and their types are detected automatically. If the system makes mistake you will be shown a script to fix mis-detected columns.