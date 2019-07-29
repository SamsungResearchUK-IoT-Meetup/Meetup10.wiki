# Welcome to the Meetup10 wiki!
![IoT Main Image](https://github.com/SRUK-IoT-Meetup/assets/blob/master/images/iot-main.png)

IoT Meetup July  1st August
This meetup is delayed by 1 day due to it falling on the [Science Museum Lates in London](https://www.sciencemuseum.org.uk/see-and-do/lates)

**Part 1 (First hour)**
I'll be going over how to flash firmware onto the Micropython boards, install a WiFi manager and setup/install the [MicroWebSrv](https://github.com/SamsungResearchUK-IoT-Meetup/MicroWebSrv). Probably the most impressive meetup we have had in terms of 'wow factor'. Not to do with me, but simply standing on the shoulders of giants!

**Part 2** will be our ongoing projects. The rest of the evening we will be working on using the Samsung One UI Web framework to make our micro web server look nice!

I’d like to encourage practitioners to bring their own laptops – this workshop is all about ‘doing’ and ‘experimenting’. If you don’t have one reply to me and I can help sort a temporary one. I also have a few more micropython boards for people to play on.
I’m looking for a helper to assist in taking down the equipment – please respond if you can help! We now have a lot of boxes!
 
# Part one (4:00 – 5:30)
This is all about flashing [firmware onto our board](https://github.com/micropython/micropython/wiki/Building-Micropython-Binaries), getting threads working, installing the [MicroWebSrv and setup](https://github.com/SamsungResearchUK-IoT-Meetup/MicroWebSrv). Hopefully anyone following will be able to run a tiny web server which even has python templates, URL routing using python decorators, mime type and common httpReq, httpRes methods for dealing easily with REST and Web Sockets.

Come along and be amazed!


# Part two (5:30 – till end…)
Fun Project Work

The prototype now has a Wifi manager allowing it to setup as AP or connect to other Wifi networks. I'll be looking at making my microserver web pages look nice using the Samsung One UI.
You can have a look at our [setup guide](https://github.com/SamsungResearchUK-IoT-Meetup/projects/wiki/Setup-Guide) for our python platform here. To guide you through setup of the WiFi manager it's in the [WiFi project folder](https://github.com/SamsungResearchUK-IoT-Meetup/projects/tree/master/micropython/multimode-sensor/wifi). This will eventually have it's own Wiki page! At the time of writing it was not done!

Going on from this we will be using the ONE UI Samsung web framework to make our pages look nice! More info can be found [here](https://github.com/SamsungInternet/OneUI-CSS) on that project.

This is all work in progress, so IT WILL CHANGE daily and is not fully complete!

And as a reminder, the projects is on [Gitbub](https://github.com/SamsungResearchUK-IoT-Meetup/projects), we now have a [HLD](https://github.com/SamsungResearchUK-IoT-Meetup/projects/wiki/High-Level-Design) and people can track and get involved in tasks on [our KANBAN](https://github.com/SamsungResearchUK-IoT-Meetup/projects/projects/1). This is still a WIP. In case anyone has forgotten we have a ‘challenge’ to build a sensor farm in the building connecting to IoT gateways based on the Mozilla IoT Gateway. Data from the farm will be pipelined into the AI groups systems.


