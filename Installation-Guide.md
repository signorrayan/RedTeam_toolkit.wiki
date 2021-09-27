
Currently only tested on Debian/Ubuntu. If you have tested in any other distribution and all the tools run smoothly, to add the distribution to this guide,\
please refer to the [contributing section](https://github.com/signorrayan/RedTeam_toolkit#trident-contributing).
### Ubuntu/Debian
- #### Install Required packages:
```bash
$ sudo add-apt-repository ppa:longsleep/golang-backports
$ sudo apt update && sudo apt install python3-pip python3-venv python3-django golang-go postgresql postgresql-contrib nmap git openvpn freerdp2-x11 tigervnc-viewer 
$ wget https://github.com/RustScan/RustScan/releases/download/2.0.1/rustscan_2.0.1_amd64.deb && sudo apt install ./rustscan_2.0.1_amd64.deb
$ git clone https://github.com/signorrayan/RedTeam_toolkit.git && cd RedTeam_toolkit
```
- #### Set-up Postgresql DB for django:
(set-up your password or you can set-up your new user & role):
```bash
sudo passwd postgres
```
login and create a new user and the database:
```postgresql
$ sudo -u postgres psql

postgres=# CREATE DATABASE redteam_toolkit_db;
postgres=# CREATE ROLE redteamuser with SUPERUSER CREATEDB LOGIN ENCRYPTED PASSWORD '147r258r'; -- we use this password in django settings.py
postgres=# GRANT ALL PRIVILEGES ON DATABASE redteam_toolkit_db TO redteamuser;
postgres=# ALTER DATABASE redteam_toolkit_db OWNER TO redteamuser;
postgres=# \q
```

- put your ``` SECRET_KEY ``` in a new file ```.env ``` (you can generate the key in the online sources, search: Django Secret Key Generator)
. Here is where to create the file:
```
RedTeam_toolkit/
├─ Demo/
├─ RedTeam_toolkit/
├─ toolkit/
├─ manage.py
├─ .env
```

```python
# .env

SECRET_KEY = 'Your Secret Key'
```

- #### active venv and Install the python packages:

```
$ python3 -m venv venv
$ source venv/bin/activate
$ pip3 install -r requirements.txt
```

- #### Database migration:
```
python manage.py makemigrations
python manage.py migrate
```

- #### Create a superuser to manage admin page :
you will need this user to login in the Web-UI
```
python manage.py createsuperuser
```
- #### Start the project :
```
python manage.py runserver
```

- #### You can access that via:
``` 127.0.0.1:8000 ```

and you can login with your superuser or create a new user through:
``` http://127.0.0.1:8000/sherlockholmes ``` admin page.\
Enter your superuser information and in the management page, you can add a new user.

login and start using that.\
if you have any question about the Installation, ask me in the issues section.
