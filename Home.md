Unfortunately after around 2 years giving support to this app, I am stopping it's development.

I am really sorry it had come to this. I greatly enjoyed developing this ever since I was still on college. Right now, however, I find myself out of time to spend on making this even better, developing new features and fixing occasional bugs that pop up once in a while. Therefore, I have no option but to stop. 

A recent change on the e621.net server has completely blocked every request sent from my app, and while it is pretty easy to solve that, this would only cause them problems, so I won't do that the usual, automatic way.

Users who still wish to keep using the app can find a final release of mine [here](https://github.com/e621Mobile/E621Mobile/releases/tag/final). It does not send the app flag, so searches work as intended.

I have also made all of the source code public, for both the Android app, and a few django apps that worked together with the app as online services. You can find it all available [on this github page](https://github.com/e621Mobile)

For anyone who wishes to fork the code, I encourage you to do that. I made a few changes to the master branch in order to make it working without any of those online apps. I also am available to help you by answering your questions on [e621@beastarman.info](mailto:e621@beastarman.info)

Thank you very much for everyone's support!

### For those who are interested in working on this project

Now that the source code has been opened I no longer will provide any support to this app. I would like, though, to forward a concern from the official E621 staff

The local search feature depends on a dump from all tags and tag aliases available on E621. This dump has proved to be a huge load on their servers, therefore app access had to be blocked.

I would like to make just a small request regarding this. I do not wish to wipe all the local functionality because of this, so the course of action I'd take would be to write a new service - like the other django apps on this account - to clone the tag structure and them make the app request it from the service instead of directly from e621. That way the feature can live without being an issue for their servers.