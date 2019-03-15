##### PREREQUISITES

- Python 3.6 or >
- pip3

##### PYTHON 3 PREREQUISITES
- flask
- colorama
- sqlite3
- flask_login
- shutil
- re
- os
- secrets
- python-nmap
- smtplib
- email
- pylatex
- qrcode

#### CLONE

```sh
$ git clone https://github.com/UndeadSec/SocialFish.git
```

#### SETUP PYTHON3 & PIP3

```sh
$ sudo apt-get install python3 python3-pip python3-dev -y
```
_Read more about Python 3: https://www.python.org_

_Read more about Python Package Installer(PIP): https://pip.pypa.io/en/stable/_

#### SETUP PYTHON3 REQUIREMENTS

```sh
$ cd SocialFish
$ python3 -m pip install -r requirements.txt
```

#### CHANGE APP SECRET KEY

File: SocialFish/core/config.py
```python
APP_SECRET_KEY = '<CHANGE ME SF>'
```