Welcome to the BITion3 wiki!

To 2016, it's been one year from the day when BITion created. BITion helps students in Beijing Institute of Technology login the campus network automatically.One year, day by day, it works and grows.

Today, BITion is reborn and named "3" because of total refactoring.And as a matter of fact, this is truly the third version, as it was called "BIT_NetCheckin" and "BIT_NetCheckin2", and I don't like this strange C/Cpp-like style.Thus, the new name is "BITion3", which may remind you of "Psiphon3", another great app for connectivity. :laughing: 

## History
[BIT_NetCheckIn](https://github.com/entalent/BIT_NetCheckIn) is the first version of BITion, while it was not call BITion and this is owned by **[@entalent](https://github.com/entalent)**. And I just participate in this project.
Later, I noticed that we can automatically login when WiFi state change was detected. I start to add code into the repo and the owner think that version was too ugly to update. So a new repo was created.

Then [BIT_NetCheckIn2](https://github.com/LangleyChang/BIT_NetCheckin2).The HTTP connection code was inherited and all the other code was new. I added auto login logic, although the complexity was beyond my expectation. The version name went from "0.1", "0.2", "0.2.1" to "0.3", "0.3.1"...finally "0.5". As the code enlarged, the old bugs were fixed together with new bugs appear. Today, when I review it, I can find too much bad code around. Memory leak, logic confusion, deprecated usage or even spelling mistakes make me determined to re-plan and re-create this app.

It's been one year, and I've learnt more about android and development this year. I'm going to apply what I've learnt to this app and activate it again.

## Resources
* [Core concepts](https://github.com/LangleyChang/BITion3/wiki/Core-concepts)
* Useful API