ReadOpenly is a point of access for learning. Its purpose and vision is to provide links to open source text books and learning materials. The idea for it was inspired by <a href="http://news.byu.edu/archive15-oct-textbooks.aspx">this</a> article published by a few professors at BYU. The research intrigued me greatly and I grew quite interested. I was able to get in contact with one of the professors in charge of the research, John Hilton III. He provided us with further materials to look into.

After starting the project, we were pointed to <a href="http://open.umn.edu/opentextbooks/">this</a> resource. It is another effort to do a similar thing: provide quality learning materials at no cost.

#### Alex Andrews

After trying to approach React like any other new language (trying to learn it on the fly), I quickly realized this would have a learning curve. And it sure did.

But after some late nights with the docs, here are some of the features that I was able to implement:

- Site Navigation.![](/home/alex/Pictures/Screenshot from 2015-12-10 23:30:48.png)
    Implementing the navigation bar. It is stateful, displaying different options depending whether the user is logged in or not. This was the first feature I was able to get working and started getting me excited about react. 

- Login & Registering of users.
    The login & register was able to be implemented using the List-o-matic as a patter to follow. We were even able to successfully hash and salt users passwords. After doing so together we were able to set things up with the database and put users in there. The page was fun to design, style wise, but it was also very fun to implement the behavior and functionality of it.

- Submitting Resources
    One key feature we want to give users is the ability to add resources they are familiar with and like. I designed this page and Will and I together were able to implement accepting all the values and storing the resource in the database. Our idea is that we will have "textbooks", as well as scholarly articles, and other reliable sources for people to gain knowledge about. 

- Displaying to users a list of all resources.
    Users can find the textbooks/resources they need for a given topic by searching, or browsing. Ideally, we could have made a much more user friendly browse (by topic, alphabetic, etc) but we didn't have time. However, displaying all the library items in the database was no small task. It was very challenging to learn how to get that information correctly from mongo, and then be able to style and display it a little for the user.

- Displaying to users a list of resources they have added to their "library".
    Presumably, users will want to have their own library. Resources that they have saved over time that they can search and get quick access to. I implemented the ability for a user to select the items they would like to have attached to them, and then the ability for them to display those selected resources on the 'Library' tab. This was fairly similar to the previous feature, but filtering the results by the user was also another trick. It took some time to figure out, but ended up being a great learning experience. Additionally, it was fun to allow users to add to their library by clicking on the resource.


