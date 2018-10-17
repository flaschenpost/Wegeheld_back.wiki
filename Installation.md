Pre-requirements

* Install Python
* Install pip [https://pip.pypa.io/en/stable/installing/](https://pip.pypa.io/en/stable/installing/)
* install virtualenv `pip install --user virtualenv`

* clone Wegeheld_back (`git clone https://github.com/flaschenpost/Wegeheld_back`)
* enter directory `cd Wegeheld_back`
* create virtualenv `virtualenv venv`
* activate virtualenv `. venv/bin/activate`
* install packages ``pip install `cat requirements/base.txt` ``

* in `wegeheld/settings.py`, Sektion `DATABASES`, Datenbankeinstellungen eintragen
* python manage.py makemigrations
* python manage.py migrate
* 