# Domain Model for Online Game Engine

Administrator and User both use an email and password in order to login. These fields are inherited from the Person class.

Administrators are assigned a group of Users that they can manage. They are able to change the visibility of User Webpages and Games. They also have the authority to delete user content that they find to be inappropriate. Administrators can also choose to feature games in order to have them shown on the homepage of managed users.

Users have the ability to create Games and personalized Webpages, which they can use to advertise themselves and their creations. They are also able to rate and play other Users' games.

Ratings consist of a rating (out of five), an optional comment, and a date. 

Games consist of a name, description and category. Game data is stored in XML scripts. Games are split into scenes, which are stored in separate XML scripts. All assets are lazy loaded when required, since XML scripts only contain links to the assets. This was done in order to reduce the amount of data being loaded at any one time. 