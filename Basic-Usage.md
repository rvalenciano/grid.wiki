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


_Please notice that when deleting the grid or node, this will have effects only in your current session. For persisting this changes in the database, save the grid._