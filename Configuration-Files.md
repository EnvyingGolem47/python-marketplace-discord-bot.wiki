## baguette_config.json
Should look like this:
Just replace the \<DISCORD_ID\> with an actual discord id and \<EMOTE\> with an emote from Unicode
```json
{
    "ticket_emoji": {
        "<DISCORD_ID>": "<EMOTE>"
    }
}
```
Please put this file in the `data` folder.

## .variables.json
This should only be changed once during the initial setup of the bot. Except when needing to add more graveyard categories.
```json
{
    "token": "",
    "guild_id": 1,
    "ticket_category_id": 1,
    "transcript_channel_id": 1,
    "graveyard_category_id_list": [],
    "shop_admin_id": 1,
    "shop_staff_id": 1,
    "sql_hostname": "",
    "sql_database_name": "",
    "sql_username": "",
    "sql_password": "",
    "sql_port": 1,
    "sftp_hostname": "",
    "sftp_username": "",
    "sftp_password": "",
    "sftp_port": 1,
    "sftp_image_directory": "",
    "image_url_prefix": "http://exmaple.com/"
}
```
This file will be created in the `data` folder, and should remain there.

#### "token"
This <u>string</u> is the Bot's token provided by Discord.

#### "guild_id"
This <u>integer</u> is the Discord Server's ID that you will be using as the Marketplace Server.

#### "ticket_category_id"
This <u>integer</u> is the Category ID that the Bot will create new shop creation tickets in.

#### "transcript_channel_id"
This <u>integer</u> is the Channel ID that the bot will send shop transcripts when they are closed/reclaimed.

#### "graveyard_category_id_list"
This <u>list</u> of <u>integers</u> contains any/all categories that are NOT Districts, but you would like to have shops work properly in. 

Such as a graveyard category to move shops that are about to be closed.

#### "shop_admin_id"
This <u>integer</u> is the Role ID for the Role that should have access to the admin only commands. *Admins should also have the staff role talked about below.*

#### "shop_staff_id"
This <u>integer</u> is the Role ID for the Role that should have access to any of the normal staff commands.

#### "sql_hostname"
This <u>string</u> is the hostname/address to the SQL Server

#### "sql_database_name"
This <u>string</u> is the datbase name that will be used in the SQL Server

#### "sql_username"
This <u>string</u> is the username that will be used to access the database in the SQL Server

#### "sql_password"
This <u>string</u> is the password that will be used to access the database in the SQL Server

#### "sql_port"
This <u>integer</u> is the port the SQL Server is running on

#### "sftp_hostname"
This <u>string</u> is the hostname/address to the SFTP File Hosting Server

- OR type DISCORD to store images inside of the same Discord Server

#### "sftp_username"
This <u>string</u> is the username used to connect to the SFTP Server

#### "sftp_password"
This <u>string</u> is the password used to connect to the SFTP Server

#### "sftp_port"
This <u>integer</u> is the hostname/address the SFTP Server is running on

#### "sftp_image_directory"
This <u>string</u> is the path from the home directory of the SFTP Server that the image should be stored in.

- OR type the Channel ID of where to store the images. (Requires `"sftp_hostname"` to be set to `DISCORD`)

#### "image_url_prefix"
This <u>string</u> is the URL that all the files will be stored at