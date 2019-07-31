This needs more details, and will change as the project improves, but for now-

### dependencies on the pi
this project uses the adafruit python dht library which can be installed on your pi as follows

`sudo apt-get update`

`sudo apt-get install build-essential python-dev python-openssl git`

`git clone https://github.com/adafruit/Adafruit_Python_DHT.git && cd Adafruit_Python_DHT`

`sudo python setup.py install`

### dependencies on the webserver
You will need RRD python libraries on your webserver, installation will depend on your OS

### installation
Copy the entire project to the root of your webserver (or sub-directory as desired)
edit files looking specifically for the comments noting what needs edited per your specific installation.

copy the files from the 'deploy' folder to your raspberry pi with the sensor attached.
edit the line in the 'location.txt' file to a meaningful identifier for where you are setting up the sensor.
setup a cron job to fire the sensor-push.py script every minute.