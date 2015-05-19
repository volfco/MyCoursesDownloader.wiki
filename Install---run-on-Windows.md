# Install Python 3.4 #
Download and Install https://www.python.org/ftp/python/3.4.3/python-3.4.3.amd64.msi

# Install requirements #
1. Open a PowerShell
2. Run 

    C:\Python34\Scripts\pip.exe install requests BeautifulSoup4

# Download #
Download mycoursesdownloader.py from https://raw.githubusercontent.com/volfco/MyCoursesDownloader/master/mycoursesdownloader.py

# Run #
Now, in the powershell window you have open, use the cd command to change where you downloaded mycoursesdownloader.py. Now run

    C:\Python34\python.exe .\mycoursesdownloader.py -u <RIT Username> -p <RIT Password> -d MyCourses