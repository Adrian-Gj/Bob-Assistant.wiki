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
The default files contain various information you have told Bob and the _info.bob_ also holds the last values of _.dynamics.bob_ (I'll get to that later). 

The _.info.bob_ file holds the info on `what` objects are and `who` people are (don't tell any one but Bob can't distinguish between the two... yet). 

The _.info_was.bob_ file holds the same info as _.info.bob_ does, but in past tense (i.e. `what is` > _.info.bob_ **vs** `what was` > _.info_was.bob_).

The _.location.bob_ and _.location_was.bob_ files hold the same data as _info.bob/info_was.bob_ but for `where` objects are/were.

The _.time.bob_ file holds info on `when` something is happening or has happened.

##### The optional files
The two optional files are used the for expansion of Bob's capabilities. 

The _.commands.bob_ file holds the data of commands you can ask bob to do. These can be added manually or by asking bob:

`to do "name of command" do "the command you will run"`

The _.dynamics.bob_ file holds data that will be added to _info.bob_ every time you are prompted to enter the next command. That data can be 'dynamic' in the sense that the values of the data can change over time (e.g. `what is the time` will always change based on the time of day). 

_.dynamics.bob_ can only be edited by manually editing the file.