# Using Speedflow

Now you have installed and configured speedflow, this is how to use it.

## Set the scheduler
Speedflow uses cron scheduler to act. Once you define the configuration run:

`./sfSchedule`

This will read config file and configure cron to run in the frequency you set.

If you want to turn of, just set `FREQ=0` in config file.

## Running the script.

Once you already set it up on cron, just wait for it to run. After that, you will get a log folder on the root of your installation. Try:

`tail -f /opt/speedflow/logs/speedflow.log`

All set, now its just to follow your internet speed.




