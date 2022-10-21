Welcome to the TaskyInsomnia wiki!


This is prepared configuration for Tasky App API.

## Installation

1. Install Insomnia Client

Download from [https://insomnia.rest/download](https://insomnia.rest/download)

2. Install insomnia-plugin-customtimestamp Plugin
[https://www.npmjs.com/package/insomnia-plugin-customtimestamp](https://www.npmjs.com/package/insomnia-plugin-customtimestamp)

This plugin allows to dynamically set currentTimeStamp + some Time in requests.

Insomnia -> Preferences -> Plugins 
Paste "insomnia-plugin-customtimestamp" and click Install Plugin

<img width="796" alt="image" src="https://user-images.githubusercontent.com/3274407/197050987-66da6bc8-3451-4aad-b2bc-e55232bf55be.png">

3. Import tasky Collection from GitGub

Insomnia -> create -> URL
Paste <br>
https://raw.githubusercontent.com/Artik20003/TaskyInsomniaApi/main/InsomniaTasky.json

<img width="595" alt="image" src="https://user-images.githubusercontent.com/3274407/197081273-e72d08a1-cc53-49dc-a357-49f853448b4f.png">
<br>
<img width="803" alt="image" src="https://user-images.githubusercontent.com/3274407/197081253-a35b4061-d206-4324-bad1-b23fb5fa8ed9.png">

You will see a new document  - click it!
<br>
<img width="236" alt="image" src="https://user-images.githubusercontent.com/3274407/197081397-d6383c72-0e5c-4e2f-84eb-45b459053740.png">
<br>
Go to debug tab
<br>
<img width="1206" alt="image" src="https://user-images.githubusercontent.com/3274407/197081534-b97f7661-ea1c-467c-a94d-84953ec4458a.png">
<br>
Select Tasky Environment
<br>
<img width="660" alt="image" src="https://user-images.githubusercontent.com/3274407/197081609-52793b74-f734-49b6-b1fe-1fe58f952eaf.png">
<br>
Click Manage Environment

The fields selected you should set by yourself
<br>
<img width="880" alt="image" src="https://user-images.githubusercontent.com/3274407/197081716-800f5d91-c8aa-4169-b6e9-0154cdb076fc.png">
<br>
* "X_API_KEY": "YOU_API_KEY", - individual key from Philipp
* "TIMEZONE": "Europe/Berlin", - your timezone
* "FULL_NAME": "Artem Duz", - your Name
* "EMAIL": "duz@gmail.com", - your email (Not important to be real)
* "PASSWORD": "Qwerty1234" - Set the password for the User (from 9 symbols containing Uppercase and lowercase)
* Explore the API!


## USING METHODS

First register your user
<br>
<img width="946" alt="image" src="https://user-images.githubusercontent.com/3274407/197082021-d42bef6d-e2c4-4e4a-9ffd-af6e5ebde677.png">
<br>
Just click send - all fields will be imported from environment variables you set before

Now login 
<br>
<img width="932" alt="image" src="https://user-images.githubusercontent.com/3274407/197082206-447c1abe-a284-4730-90b9-088017a93da4.png">
<br>
Now you got the JWT that will be used in all the next requests Automatically!)

Then You can create several Events, Tasks And Reminders.
You can find POST Methods in Event, Task And Reminder. Just Click Send, everything is done for you)

After You **MUST** call GET Agenda Method.

You need to call Agenda method because the ID for Tasks Reminders And Events for PUT GET and DELETE methods automatically set as a variable from the GET agenda response as a first instance object.

Now you can experiment with get put and delete methods for each instance.

**IMPORTANT**
If you call delete method, you obviously can't call it one more time.
To get a new ID to delete call the GET agenda method one more time, so the new ID were initiated.
If you delete all the entries of instance just Create a new one with Post methods

Good Luck! 
Artem Duz.
+79168235636 - Whatsapp
@artemduz - Telegram
Feel free to ask questions)







