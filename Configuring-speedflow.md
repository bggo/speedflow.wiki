# Introduction
Once you have speedflow installed, the first thing you need is to configure it.

# Configuration file
The only config file for speedflow is config in the root of your installation. (Note if you change it before install, the paths bellow are not the same)

`# /opt/speedflow/config`

# Config file excplanation

This configuration sets witch user will be in charge of running the script.

`SF_USER=speedflow`

SF_PATH defines the root path for your instalation

`SF_PATH=/opt/speedflow`

Defines Logs Directory

`LOG_DIR=/opt/speedflow/logs`

Defines a name for logfile

`LOG_NAME=speedflow.log`

Defines the frequency speedflow will run. Only avaiable 1, 5, 10 and 30 minutes.

`FREQ=1`

Sets the TMP diretory

`TMP_DIR=/opt/speedflow/.tmp`

Configures the timezone

`TZONE=Brazil/East`

Set if the script will send results for a powerbi streamming dataset. (True / False )

`SENDTOPBI=True`

Defines the RestApi url to send data

`REST_PBI="https://api.powerbi.com/beta/cef04b19s-7776-4a94-b89b-375c7g7a8f936/datasets/b4949e67-5274-4518-aefa-6e6df80b4580/rows?key=byGbF2mauYDRRpM04PXs2yLt06jmoBYLMeoPTJeOqz%2BsEzFnYVHRk%2B2lo4V%2Bhly2fW60s3OOBcM90Om1tYNIDpg%3D%3D"`
