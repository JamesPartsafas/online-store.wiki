### Participants
James Partsafas, Christina Darstbanian, Ghaith Chrit, Divleen Kaur Ahluwalia, Sriram Kanagalingham, Tony Yang, Jan Mikhail Alexei Ong

Meeting was arranged for January 7, 2021 for initial discussions on a tech stack.

Discussion was separated into 3 sections: Database, Backend, Frontend

### Database
#### SQL vs NoSQL: 
- NoSQL: Scales horizontally. Has a more flexible schema. Certain implementations may encounter difficulties with ACID properties. Does not model relations well.
- SQL: Scales vertically. Has a more defined schema. Most implementations respect ACID properties. Models relations well.

*Decision*: A SQL database suits our purposes better. For an online store, respecting ACID properties is important and complex relations (such as those between users, orders, and products) must be modelled. As the store is expected to remain relatively small, the horizontal scaling of a NoSQL approach is less attractive.

#### SQL Database
- MySQL: Wide availability. Many team members have familiarity with it. Support from many backend languages is easier to set up.
- Postgresql: It is object-relational, which may be useful in certain instances. It is easier to set up on certain hosting services, such as Heroku.

*Decision*: Postgresql suits our needs better.

### Backend
- PHP Laravel: Many team members are familiar with PHP. Laravel allows easy implementation of important features, such as user authentication and database access. Laravel also has a built in templating system.
- C# ASP.NET Core: Useful for large-scale enterprise solutions, which our application is not expected to reach. Requires complex configuration, especially for team members working from a non-Windows machine. Hosting can be expensive.
- Node.js + Express: Allows team to use Javascript for both frontend and backend. Works well with IO-heavy applications. It runs on a single-threaded event-based asynchronous event loop, which may be complex for certain team members and reduce productivity until it is fully understood.

*Decision*: PHP Laravel suits our needs more closely and integrates well with our database and frontend.

### Frontend
HTML, CSS, and Javascript are used by necessity. Additionally:
- SASS: Allows for easier reuse of styles. May require additional configuration to compile down to CSS.
- Bootstrap: Allows easy access to many existing styles. Increases the website download size, however many users already have Bootstrap cached on their machine.
- Tailwind: Very verbose. Does not separate style and markup.
- React: Allows for a seamless UI, especially if built as a multi-page app. Increases initial page load time. May have implementation difficulties, such as complex requirements for state management.

*Decision*: SASS and Bootstrap suit our needs and integrate well with Laravel's Blade templates.