# The Files
### In the current version of Bob-Assistant at time of writing (25/10/18 < English date) there are:
#### 5 Default files (created on first run):
* .info.bob
* .info_was.bob
* .location.bob
* .location_was.bob
* .time.bob
#### And 2 Optional files (created by typing in "create templates"):
* .commands.bob
* .dynamics.bob

Each of these files has its own purpose.

##### The default files
The default files contain various information you have told Bob and the "info.bob" also holds the last values of ".dynamics.bob" (I'll get to that later). 

The ".info.bob" file holds the info on _what_ objects are and _who_ people are (don't tell any one but Bob can't distinguish between the two... yet). 

The ".info_was.bob" file holds the same info as ".info.bob" does, but in past tense (i.e. _what is_ > ".info.bob" **vs** _what was_ > ".info_was.bob").

The ".location.bob" and ".location_was.bob" files hold the same info but for _where_ objects are/were.

The ".time.bob" file holds info on _when_ something is happening or has happened.

##### The optional files
The two optional files are used the for expansion of Bob's capabilities. 

The ".commands.bob" file holds the data of commands you can ask bob to do. These can be added manually or by asking bob:

`to do "name of command" do "the command you will run"`

The ".dynamics.bob" file holds data that will be added to "info.bob" every time you are prompted to enter the next command. That data can be 'dynamic' in the sense that the values of the data can change over time (e.g. `what is the time` will always change based on the time of day). 

".dynamics.bob" can only be edited by manually editing the file.