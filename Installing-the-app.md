Steps:

Install python 2.7
Clone the repo
Run pip install -r requirements.txt
sudo apt-get install celery
sudo apt-get install rabbitmq-server
service rabbitmq-server start

In 1 terminal run:
python manage.py runserver

In another terminal run:
celery -A canvas_cutting worker -l info

Open a browser and go to:
http://localhost:8000/cutter/

Run the app! It should email you a set of turfs