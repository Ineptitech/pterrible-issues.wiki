If you haven’t completed the initial setup, [go do that first](Getting-Started).

## Find your Server ID

Every server on the panel has a unique ID that’s used to identify it. This is not the same as the server name. To find your server ID, do one of the following: 

1. Go to the server console in the panel and copy the last part of the URL.
IMAGE NEEDED
2. Use the command `?user servers` to list all servers that your account can access.

Copy the ID of the server you wish to use. It will look something like *a1b2c3d4*.

## Creating a Mirror

Create a new channel to use as the mirror. You can use an existing channel, however, please keep in mind that any channel used for a mirror is effectively unusable for regular conversations.

Enter the command `?mirror link serverid #channelname` , replacing “serverid” with the ID of your server that you found in the last step, and replacing #channelname with the name of the channel that you created (if you send this command in that channel itself, you can leave out the channel name, the bot will use the channel that the command was sent in automatically). 

Click the thumbs up to verify, and it should start outputting the feed! If nothing appears, make sure your server is running. 

## Removing a Mirror

Removing a mirror is easy! Simply run `?mirror unlink #channelname`, replacing #channelname with the name of the mirror channel. You can also use the server ID here. 

Create the channel you would like for the console mirror. Only one channel per mirror. Run the command "mirror link" followed by the server id and the channel, or leave blank for current channel. For an example: "?mirror link 8e91da53 #my-gmod-server", or "?mirror link 8e91da53 675449896316436541"