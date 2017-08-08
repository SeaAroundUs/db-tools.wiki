# Usage

When you run massive updates on the cloud, it is critical to scale up the servers. The server can be scaled up via the Amazon Console method, but it is discouraged as one small mistake on the console can result in major problems. Instead, the RDS tool limits its user to __only__ scaling up/down the server.

The total run time of processes is dependent on your own PC. However, without scaling the server, it will be a lot slower as the amount of concurrent threads that can be run will be limited. Also, if you hog resources (ex. from the production server), the public facing the www.seaaroundus.org site will be slow too. We need to run this in case some user happens to use the server extensively during your run.

# Setup

* Please ensure that you have python and that all of its packages have been [installed properly](https://github.com/SeaAroundUs/lore/wiki/Python). To ensure that your packages are present and updated, run `pip install -r requirements.txt` in the parent directory.

* In the Command Prompt (CMD), run `pip list` to see if you have the boto3 package. If you do not, run: `pip install boto3`

* Change directory (cd) to your user directory: `cd C:\Users\name`

* Create a new folder: `mkdir ".aws"`

* In this directory, which may be hidden, create [config](https://github.com/SeaAroundUs/db-tools/blob/master/templates/config) and [credentials](https://github.com/SeaAroundUs/db-tools/blob/master/templates/credentials) files. Note that the Access Key ID and Secret Access Key need to be filled in for the config file.

* Navigate to the top directory of the db-tools repo: `cd <db-tools directory>`

* Run: `python rds.py`

* Enter the [credentials](https://github.com/SeaAroundUs/db-tools/wiki/DB-Connection) for the QA or production server and then press the Test Connection button.

# Procedure

* Press the refresh button to view the Current Instance Size.

* In the Scale to box, select the target instance size and press Update.

* Allow the server time to modify. You can click the Refresh button to see if the process has completed.

* Scale the server back down when your task is complete.

# Instance Sizes

The current RDS tool limits its users to four instance sizes but more information can be found [here](http://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.DBInstanceClass.html). It is important to note that you **must always** remember to scale the server back to it's default instance type when your task is complete. Scaling the server can be very costly!

| Instance Size | Concurrent Threads | Default Instance |
|:-------------:|:------------------:|:----------------:|
| db.t2.large   | 2                  | QA               |
| db.m4.large   | 4                  | Prod             |
| db.m4.2xlarge | 8                  |                  |
| db.m4.4xlarge | 16                 |                  |

