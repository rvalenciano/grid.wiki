# Grid Usage

This is an express application designed for the usage of creating grid data structure as it's described in GQM Strategies approach for business related models. Also provides a convenient way to link it with COBIT strategies.


## How to use this?

This wiki page provides a quick guide of how to use this system

The URL where this app is deployed is in [here](https://heroku-grid-8080.herokuapp.com/):


### User management

This system has a user authentication system. 

![login](https://user-images.githubusercontent.com/5366444/30786359-e11bd44a-a131-11e7-94b5-1cddf698ccb9.png)

If you don't have an account, please create one.

![signup](https://user-images.githubusercontent.com/5366444/30786375-e160521e-a131-11e7-9b35-4c888c1ed593.png)

Then you'll redirect to the profile page with your newly created user.

You can log out and log in again:

![login](https://user-images.githubusercontent.com/5366444/30786360-e11db436-a131-11e7-9912-1dc1a0b7802d.png)

After you log in, you'll be redirected to a profile page where you can change your name. (In the future, more statistics like saved grids can be listed here).

![profile](https://user-images.githubusercontent.com/5366444/30786356-e11133a0-a131-11e7-9015-e08f531be667.png)


### Cobit

The cobit is a D3js treemap structure. You can easily navigate to check the different COBIT strategies:

![cobit1](https://user-images.githubusercontent.com/5366444/30786349-e0efd566-a131-11e7-81a6-cf52dd0089c3.png)

Just click on the frame you want to dive in.

![cobit2](https://user-images.githubusercontent.com/5366444/30786350-e0f9cb98-a131-11e7-94f4-64cbb532f51c.png)


### Grid

The grid page looks like this:

![grid](https://user-images.githubusercontent.com/5366444/30786377-e16a99a4-a131-11e7-82ae-5702430d0f14.png)

At the left, you can see the button panel:

![panel](https://user-images.githubusercontent.com/5366444/30786348-e0eca4f4-a131-11e7-9288-be95ba6eb583.png)

At the right, you can see the canvas where the nodes will show. If you click on add node, the following modal will appear.

![addnode](https://user-images.githubusercontent.com/5366444/30786351-e10018fe-a131-11e7-9156-89cc13fe5fa0.png)

The modal will change depending of the type of node you're gonna add.

![typenode](https://user-images.githubusercontent.com/5366444/30786378-e171b892-a131-11e7-97ac-8824d6453aa9.png)

* Strategy Node:

Fill a name, description, a percentage of the overall goal and a COBIT related strategy.

* Objective Node:

Fill a name, description and 1 to N existing strategy goals to relate to. An objective node shouldn't exist without strategy goals related.

![addedstrategynode](https://user-images.githubusercontent.com/5366444/30786352-e101bed4-a131-11e7-8a03-0382eb1acd31.png)

Once added the node, will display in the canvas. With this node, if you double click, it will display a details modal.

_Please notice that when adding a node, this will have effects only in your current session. For persisting this changes in the database, save the grid._


![nodestrategydescription](https://user-images.githubusercontent.com/5366444/30786371-e14f3c5e-a131-11e7-8345-71e3932f56c2.png)

At the bottom of the modal, there are 3 buttons to use.

![bottom](https://user-images.githubusercontent.com/5366444/30786372-e1557e66-a131-11e7-8ba0-17330d804ba5.png)

One of the most important features, you can jump to the COBIT strategy in the other tab. It will display with a yellow square like in the following image.

Let's notice in the node description the related COBIT strategy:

![cobitrelatedstrategy](https://user-images.githubusercontent.com/5366444/30786374-e15a6a70-a131-11e7-8ab2-58fd6626b9e8.png)

If we click the button will go to the other COBIT tab and display this:

![cobithighlighted](https://user-images.githubusercontent.com/5366444/30786345-e0e6bbb6-a131-11e7-8414-fb61d106b2ea.png)

You can return to the grid page and it will keep the added nodes even if they are not saved, since we're using the local storage of the browser to keep this elements in the session. (this will clear only if you log out or open other browser).

If you delete the node, it will delete it from the current grid.

_Please notice that when deleting the grid or node, this will have effects only in your current session. For persisting this changes in the database, save the grid._

#### Add a new objective node

Having the following scenario:

![scenario](https://user-images.githubusercontent.com/5366444/30786357-e11848d4-a131-11e7-9f22-a327620fb5bb.png)

We could add an objective node.

![addobjectivenode](https://user-images.githubusercontent.com/5366444/30786347-e0e9fe98-a131-11e7-9c58-e8d803cfa119.png)

Which will result in:

![objectivenode](https://user-images.githubusercontent.com/5366444/30786363-e131de48-a131-11e7-8724-42c3ecd9f613.png)

If we double click in the objective image:

![objectivenodedetail](https://user-images.githubusercontent.com/5366444/30786364-e132044a-a131-11e7-8b73-5cbdcc8b265c.png)

### How to save the grid? 

Just click the button related to save grid. It will display the following modal.

![saving grid](https://user-images.githubusercontent.com/5366444/30786369-e147adfe-a131-11e7-8a48-12c3d005d53c.png)

Here you can name your grid and also a list of existing grids will appear.

### Loading a grid

Just click in loading and select the grid you want to load:

![load](https://user-images.githubusercontent.com/5366444/30786358-e11a3568-a131-11e7-943d-35e40d0dbff9.png)\

### Filtering elements in the Grid

To filter elements, we have a multiple select box that will contain all listed COBIT strategies.

![filter](https://user-images.githubusercontent.com/5366444/30786361-e1242e38-a131-11e7-85d2-9da6d584716c.png)

We can pick multiple options to filter.

![multipleoptionsselected](https://user-images.githubusercontent.com/5366444/30786362-e1274280-a131-11e7-81c3-752667e7edfb.png)

If we have a scenario with two different strategy nodes:

![scenariofilter](https://user-images.githubusercontent.com/5366444/30786376-e160d3b0-a131-11e7-8b9d-8511049f741a.png)

And we filter for each of the strategies ...

![filtering1](https://user-images.githubusercontent.com/5366444/30786355-e1093b78-a131-11e7-80f4-775288a9a6e8.png)

Or

![filtering2](https://user-images.githubusercontent.com/5366444/30786355-e1093b78-a131-11e7-80f4-775288a9a6e8.png)

Also, if edges are related to them, they will be filtered.

_Please notice that filtering doesn't dissapear or delete nodes/edges, they just prevent them from displaying._


### Cleaning Local Storage

To clean local storage, just go to profile page. There will be a green button to clean local storage. This will clean stored grid when you navigate between different pages around the site.

![clean local storage](https://user-images.githubusercontent.com/5366444/30792063-a46a20ea-a174-11e7-8746-2b62386081d7.png)