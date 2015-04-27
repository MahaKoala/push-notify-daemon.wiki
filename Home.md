Welcome to the push-notify-daemon wiki!
NOTE: This is still in developement and may be unstable.

What is this?

This notification system allows you to get notifications from remote systems to your workstation and/or phone. Currently there is a desktop client in an alpha state here. Android app is also under developement.

Currently I suspect that people are more interested in the server's code which can be found here.

Sweet, let me test it!

There is a live server running on https://lotsof.coffee/p/. The server's readme has the http API's docs which should have you covered but here is a quick howto:

First, register to the server:
curl https://lotsof.coffee/p/register/ -d email=<email> -d password=<password>  Now you should receive email with an activation guide. After activating your account do the following to retrieve your token: curl https://lotsof.coffee/p/retrieve/ -d email=<email> -d password=<password>

Now that you have your token, lets test if it works, shall we? curl https://lotsof.coffee/p/push/ -d token=<your_token_here> -d body=Hello world! -d title=Hello And now retrieve your push data! curl https://lotsof.coffee/p/pool/ -d token=<your_token_here>
You should receive some JSON data, containing specified data sent on push.

How it works?

Its all done over HTTP(s) except for live TCP client and Android app. Android app registers with GCM to the server and receives ping message to make the pool request over HTTP. TCP client registers to token on the begenning of the session and then receives notifications as the come in to the server.