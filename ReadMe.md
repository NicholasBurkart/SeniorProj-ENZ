*ReadMe*



I personally used **Windows 11** with **WSL2** with **Ubuntu 22.04 LTS** and **Anaconda**.



1. To verify you are running the same system, check from the **Windows Command Prompt** or **PowerShell**:



wsl --version





2\. Similarly with Anaconda or Miniconda installed, check from a **Ubuntu** window:



conda --version





3\. If it does not work, go through the process with:



wget https://repo.anaconda.com/archive/Anaconda3-latest-Linux-x86\_64.sh





4\. Then run:



bash Anaconda3-latest-Linux-x86\_64.sh





5\. Follow the prompts and restart Ubuntu. Now type:



source \~/.bashrc





6\. And verify again with:



conda --version







If all of this checks out or you already had it installed, you can now begin to download Meep and MPB.



1\. Within the **Command Prompt**, switch to **Ubuntu** and type in the following to make sure you are running the same programs provided from this folder (there is also a .txt file if you want/need to read through what I used):



conda env create -f multistackcluster\_environment.yml



* The file was created using conda env export --no-builds. Can verify it worked by typing: *conda env list*



and seeing multistackcluster)





2\. For the web version of Python to include the files in this folder (make sure to replace the full file location with where you have it located):



cd "**\[file location]"**





3\. Now you should be able to run Python using the following commands:



conda activate multistackcluster

jupyter notebook --no-browser --port=8892





4\. (Once it finishes printing, it does provide a URL including the token I prefer to use this instead for ease) To run Python, open a new browsing tab and type in:



http://localhost:8892



(You might need a password, so be sure to know it for future use.)







Once you have it working the first time around, you should be able to fully copy and paste the following to get it working all at once:



cd **"\[file location]"**

conda activate multistackcluster

jupyter notebook --no-browser --port=8892



Then again, follow the URL or type in the http://localhost:8892. If the port is a different number like 8893, make sure to update it.

* Whenever you are running this version of Python, you have to keep the Ubuntu tab open. If you ever close it (or you can click ctrl+c twice in the prompt to close it), I will immediately end the session so be sure to save often and make backups!

