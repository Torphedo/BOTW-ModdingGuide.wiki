This page covers how to get BCML running if the batch script isn't working for you, or you don't trust it for whatever reason.

-BCML requires Python [3.8.10](https://www.python.org/ftp/python/3.8.10/python-3.8.10-amd64.exe) or [3.7.9](https://www.python.org/ftp/python/3.8.10/python-3.8.10-amd64.exe), and the [x64 Visual C++ redistributable](https://aka.ms/vs/16/release/vc_redist.x64.exe). When you open the Python installer, there will be a `Add Python to PATH` checkbox. You MUST check this box, or else BCML can't be installed.

![PATH](https://user-images.githubusercontent.com/73564623/138989406-e50c26f9-2510-4dc3-8e9e-810daa4cbff2.png)

From here, continue as normal, and install the [x64 Visual C++ redistributable](https://aka.ms/vs/16/release/vc_redist.x64.exe).

-Open a command prompt anywhere (if you don't know how, just type cmd into Windows Search). Run `pip install bcml` (in the normal cmd prompt, NOT the python console). If you run it in the python console, it will give you a syntax error. If it says that pip is not a recognized command, this usually means you didn't add Python to PATH, so go back and re-install it. You should see a bunch of progress bars, and then a success message. If it throws lots of errors, make sure you don't have Python 3.9.