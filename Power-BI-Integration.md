# PBI Integration
If you need a more robust way to see the results, follow the steps bellow.

# Create a Streaming Dataset on Powerbi
After login in your account and go to your Workspace and follow this steps:

`CREATE -> Streaming Dataset -> APT -> Next`

Set the dataset configuration to 4 fields in this order AND names: 

    `date -> date`
    `download -> number`
    `upload -> number`
    `ping -> number`

After that, you can click **next**.

Copy your Push Url, similar to this:

`https://api.powerbi.com/beta/cef04b19-7776-4a94-rb89b-375c77a8f936/datasets/f4a1faewd-f384-4340-ada6-df3654ebab26/rows?key=EJCtyNEm81fPhaTrG3%2FsVWXStZwJHkXxMitJ%2B8hmnqIC2wuIIccQG3QKiM1gC65HtMl4SwJ%2F9ALVgNDJP%2Bmb5Dw%3D%3D`

At this point you already have an streaming dataset. Next step is configure speedflow to send information to this dataset.

# Configuring speedflow:
In speedflow config file, set the the configuration bellow:

`SENDTOPBI=True`

and your URL 

REST_PBI="<YOUR-PUSH-URL>"

Now your done with the configuration, and you can play with your new dataset into PowerBi.





