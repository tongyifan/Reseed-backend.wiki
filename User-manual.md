PLEASE READ TWO PARTS OF THIS TOOL CAREFULLY BEFORE ANY OPERATIONS.

# Part1. Disk indexing tool
This is your first step in using this project. The indexing tool is used to index the disk/folder specified by the user to a JSON file contained files structure. This tool only indexes the file name and file size. And It won't read the file data.

You can find the source code in [reseed.py](https://github.com/tongyifan/Reseed-backend/blob/master/scripts/reseed.py), welcome to review and propose an optimization plan ~

You can use the following binary distribution:
* Windows(x64)：https://reseed.tongyifan.me/bin/Windows_x64/reseed.exe
* Linux(x64)：https://reseed.tongyifan.me/bin/Linux_x64/reseed
* Linux(armv7l)：https://reseed.tongyifan.me/bin/Linux_armv7l/reseed (This binary file is only packaged and tested on RaspberryPi 3B +. ​​There may be problems. If it cannot be used, please use the following Python source version)

Special reminder: this tool can only search for resources that have not changed the file name and are on the first level of the selected directory. Here're some examples.

**Examples:**
1. (Correct) Folder you want to index is `D:\[2013][RWBY Season1][BDRIP][1080P][1-10Fin+SP]`, Use `D:\` as indexing folder.
2. (Error 1: Modify the file/folder name by yourself) Folder you want to index is `D:\[EDIT_BY_YOURSELF][VCB-Studio] Re：Zero kara Hajimeru Isekai Seikatsu [Ma10p_1080p]`, but the original folder name is `[VCB-Studio] Re：Zero kara Hajimeru Isekai Seikatsu [Ma10p_1080p]`. This situation is not available, you can correct the file name before using or use hard-link.
3. (Error 2: The auxiliary file is not on the first level of the index position) Folder you want to index is `D:\GoT\Game.of.Thrones.S08E02.1080p.AMZN.WEB-DL.DDP5.1.H.264-GoT.mkv`, index the `D:\` is wrong. This tool will not check the files\folders below the first level, but you can choose the internal folders (such as `D:\GoT\` in this example) to index.

## Windows
1. Download and save `reseed.exe`. (in this example, we save it int `C:\`)
2. Hold Shift and right-click inside the folder where you saved `reseed.exe`, click to open a command line or Powershell.
3. (Optional) Use `.\reseed.exe --help` to check the help page.
4. Enter `.\reseed.exe PATH` to index files in `PATH`, eg. `.\reseed.exe D:\Downloads\` .
5. Wait patiently, you will be notified that it has been saved as a JSON file after completion.

## Linux
**Users who are unfamiliar with Linux are strongly recommended to use Windows for indexing after mapping network disks to Windows!**
1. Download and save `reseed`.
```bash
wget --no-check-certificate https://reseed.tongyifan.me/bin/Linux_x64/reseed && chmod +x reseed
```
For armv7l user, use this command:
```bash
wget --no-check-certificate https://reseed.tongyifan.me/bin/Linux_armv7l/reseed && chmod +x reseed
```
2. (Optional) Use `./reseed --help` to check the help page.
3. Enter `./reseed PATH` to index files in `PATH`, eg. `./reseed.exe /home/user/downloads` .
4. Wait patiently, you will be notified that it has been saved as a JSON file after completion.

## Python source code
**Users who are unfamiliar with Linux are strongly recommended to use Windows for indexing after mapping network disks to Windows!**
1. Install Python3 on your system, please use `python -V` or `python3 -V` to see the local Python version.
The following will use `python3` and `pip3` to describe the command.
2. Use pip to install `click`
```bash
pip3 install click
```
3. Download and save `reseed`.
```bash
wget --no-check-certificate https://raw.githubusercontent.com/tongyifan/Reseed-backend/master/scripts/reseed.py
```
4. Enter `python3 reseed.py PATH` to index files in `PATH`, eg. `python3 reseed.py /home/user/downloads`.
5. Wait patiently, you will be notified that it has been saved as a JSON file after completion.

# Part2. Web application
1. Through the above operation, you should have got a JSON file. Now let's open https://reseed.tongyifan.me .
2. Register an account, if you have already registered, just log in directly~
3. For the first time, a dialog box will pop up, please turn on the switch in front of the website you want to supplement and fill in the passkey, click `Save` to save. When you save, the dialog will close and you can open it again by clicking Logo.
4. Click the button, select the JSON file you generated in the previous step, and wait for a while (the time depends on your resources, please do not click repeatedly) the page will jump. On this page, click Logo to return to the previous page, you can select other JSON files to search.
5. On the left side of the page are all the resources contained in the file you uploaded. The ones that have been checked are exact matches (file and size), and the ones that are not checked are partial mismatches (please click to enter the website to determine whether it is needed), and there are too many differences (More than half of the resources found on the site cannot be matched) will not be displayed on the page.
6. You can click `copy to clipboard` to copy all download URLs of torrents checked. Then send it to BitTorrent client, or download via IDM.