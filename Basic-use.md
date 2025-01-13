# Basic Use

The basic function of this project is automatically downloading file listed on a webpage. For instance, a directory listing page, a GitHub repo page or a playlist.

The page is parsed using a parser, which I may explain in another page later. To download file from a webpage, you have to make sure you have such a parser for first. If not, then you will have to download it and install, or make one by yourself.

Once the proper parser is installed, you can run `main.py` to start downloading. Follow the instruction given by the output, enter the URL of the file listing page, choose the proper parser, and wait while the program is getting and parsing the page.

If everything works, the program will list every file listed on the page. Now choose the file you want to download, or use a [sort rule](https://github.com/TotoWang-hhh/spidir/wiki/Basic-use#sort-rule) by entering 0.

After choosing the files, the download will start. Now have a cup of coffee and wait! It is recommended to run the downloads on a server or by leaving your PC on for whole nights while you are less likely to use it.

# More Functions

## Sort Rule
If a 0 is entered, the program will ask to choose a sort rule. A sort rule can automatically sort out the files that satisfies the sort conditions. For example, if its name contains something, or ends with a specific file type. These files will be selected for further downloading.