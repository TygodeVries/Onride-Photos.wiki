Onride Photos supports uploading your ride photos to an online database, so they can be displayed on your website.

Currently, the plugin only supports connecting with Supabase. If you need something else, please get in contact.
Supabase was chosen because its free, and does not require any extra software or port-forwarding on your server.

# Setting up Supabase
Create a new project on supabase. Todo this, create your organization 
https://supabase.com/dashboard/organizations
<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/776bccce-420c-481e-98c2-d59c58c7a432" />

Then create a new project in this organization, you can use the default values.

## Metadata table
Go to the 'table editor' tab, and create a new table  
<img width="500" height="600" alt="image" src="https://github.com/user-attachments/assets/4e0a8fa8-d13f-4267-8294-41d6e0b3b388" />  
<img width="395" height="409" alt="image" src="https://github.com/user-attachments/assets/092e8883-b19a-4a47-a1aa-9eb767adecb5" />

## Table Columns
Name the table 'photos' and setup the following columns:  
- id = int8  
- created_at = timestamptz  
- layout = text  
- players = text  

<img width="767" height="946" alt="image" src="https://github.com/user-attachments/assets/46a2ac91-86df-456d-99c3-4691d8cffb86" />

## Setting up the Bucket
You also need a bucket, here the image data is stored.  
Navigate to storage  
<img width="427" height="482" alt="image" src="https://github.com/user-attachments/assets/4e3b21ee-8f24-405c-b711-c92f5b8e3517" />

And click 'new bucket'  
<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/ef4b4f10-5618-4235-976e-c10391005f7e" />

name it 'photos', **and turn on 'Public bucket'** as we want people to be able to look at them on our site.  
<img width="620" height="673" alt="image" src="https://github.com/user-attachments/assets/900cf071-3342-4058-b75c-97d1740eba21" />

## Plugin Settings
Next up, open the 'database.yml' file in the plugins folder.

Set 'enabled' to true, and the provider to 'supabase'

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/b4cf8591-a29c-4fd2-87a3-3f1436a89446" />

Set your project id, to the id of your supabase project. You can find this in the URL  
<img width="1037" height="547" alt="image" src="https://github.com/user-attachments/assets/c11a7cf2-d74e-42ee-a80a-cc6c6ea8202c" />

Last, navigate to 'Project Settings' -> 'API Keys' -> 'Legacy anon, service_role API keys' and copy the 'service_role secret'

Keep the 'bucket' and 'table' settings to 'photo' as those are the names we gave earlier while setting up the buckets and tables.
<img width="868" height="452" alt="image" src="https://github.com/user-attachments/assets/e33fac35-2996-452e-9ecb-d690256e5f54" />

# Reload
Save the file, and restart or /photo reload the server.

When a picture is taken in game, its data should appear in the table.
<img width="1362" height="133" alt="image" src="https://github.com/user-attachments/assets/3543aa58-da96-4a79-9986-8716fbbcb005" />

# Accessing the data on your website
To enable access on your website, go to the 'table editor', select the photos table, and 'Add RLS policy'
<img width="741" height="221" alt="image" src="https://github.com/user-attachments/assets/03b404d4-4339-4fc9-a346-1de967127480" />

Then 'Create policy'
<img width="1559" height="249" alt="image" src="https://github.com/user-attachments/assets/1f85d4b9-958b-4a34-9360-d7e2af651975" />

Add the 'Select' template, and save.
<img width="1200" height="941" alt="image" src="https://github.com/user-attachments/assets/cc05cf2d-f497-48dc-857b-47be1a0561c3" />

This allows external APIs to read the database.

[You can access a basic template here.](https://github.com/TygodeVries/Onride-Photos/tree/main/website-example)