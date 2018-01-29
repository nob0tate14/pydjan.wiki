Welcome to the pydjan wiki!

my environment  
ubuntu 16.04LTS(Japanese Remix Version)  
Eclipse 4.7 and Pleiades Japanese language Plug-in  

* when not well  
(apt searchでpython3.6が無い場合)  
sudo add-apt-repository ppa:jonathonf/python-3.6  
(when apt update was not work)  
sudo apt remove appstream  
or sudo rm /etc/apt/apt.conf.d/50appstream  

* prologue  
sudo apt update  
sudo apt install openjdk-8-jdk  

* Eclipse and Plug-in install  

* Python3.6 install  
sudo apt install python3.6  

* easy_install install  
sudo apt install python3-setuptools  

* pip install  
sudo easy_install3 pip  

* django install  
sudo pip install django  

* Eclipse setup  
pydev install on Eclipse(url:http://www.pydev.org/updates/)..  
set python interpreter,, set codestyle use pep8.. 

*動かし方  
1.リポジトリを取り寄せる  
2.djangoの開発サーバを起動する（例↓）  
python3 git/pydjan/app/manage.py runserver  
3.http://127.0.0.1:8000/ を開く  
