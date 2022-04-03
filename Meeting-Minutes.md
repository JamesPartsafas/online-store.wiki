This page includes all the meeting minutes for this project

***

## Meeting #1 January 7, 2022 - 19:30

### Participants
James Partsafas, Christina Darstbanian, Ghaith Chrit, Divleen Kaur Ahluwalia, Sriram Kanagalingham, Tony Yang, Jan Mikhail Alexei Ong

Meeting was arranged for January 7, 2022 for initial discussions on a tech stack.

Discussion was separated into 3 sections: Database, Backend, Frontend

### Database
#### SQL vs NoSQL: 
- NoSQL: Scales horizontally. Has a more flexible schema. Certain implementations may encounter difficulties with ACID properties. Does not model relations well.
- SQL: Scales vertically. Has a more defined schema. Most implementations respect ACID properties. Models relations well.

*Decision*: A SQL database suits our purposes better. For an online store, respecting ACID properties is important and complex relations (such as those between users, orders, and products) must be modeled. As the store is expected to remain relatively small, the horizontal scaling of a NoSQL approach is less attractive.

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

***

## Meeting #2 January 16, 2022 - 13:00

### Participants
Ghaith Chrit, James Partsafas, Christina Darstbanian, Divleen Kaur Ahluwalia, Sriram Kanagalingham, Tony Yang, Jan Mikhail Alexei Ong

### Decisions:

- It was tentatively agreed that the project will be deployed using Heroku.

- The project will use PostgreSQL instead of MySQL due to the ease of deployment of PostgreSQL compared to MySQL.

- Meetings are tentatively scheduled every Friday after the lecture* with the possibility of changing the meeting time to Sunday in case of unforeseen events.

*The lecture officially ends at 20:15, however the lecture can and usually ends before that.

### User Story
After examining multiple different e-commerce website, the team found three main user stories/requirements

- View of product list: The ability of the user to navigate through the website to look at different products.
- User Authentication: In order for the user to purchase products, the user must log in or register to create a new account if they do not have an account.
- Purchasing Products: This is the core functionality of the e-commerce website, where the user can add different products to their basket and then proceed to checkout. 

More details about the user specification will be released soon.

### Tasks Breakdown:

For the first sprint the assigned tasks are shown below:

- Update the Readme.md:
    * Sriram Kanagalingham
    * Divleen Kaur Ahluwalia
    * Tony Yang

- Document the meeting minute for the first meeting: 
    * James Partsafas

- Document the meeting minute for the second meeting: 
    * Ghaith Chrit

- Asset Upload:
    * Jan Mikhail Alexei Ong

- Create the user stories:
    * Christina Darstbanian

### Groups Breakdown:

Depending of the expertise of each contributor, each member was assigned into a different group.

1. Full Stack Developers:
    * Ghaith Chrit
    * Divleen Kaur Ahluwalia

2. Frontend Developers:
    * Jan Mikhail Alexei Ong
    * Christina Darstbanian
    * Tony Yang

3. Backend Developers:
    * James Partsafas
    * Sriram Kanagalingham

4. Database Developers:
    * Ghaith Chrit
    * James Pastsafas
    * Sriram Kanagalingham 

5. DevOps developers:
    * Ghaith Chrit
    * Christina Darstbanian

*Individuals are not limited to working in their area of expertise. In other words a person who is a frontend developer can work in backend development if they want to.*

### Agreed Agenda For Next Meeting
1. Decide on a team leader
2. Review tasks of sprint 1
3. Discuss sprint 2 tasks
4. Decide on the website name and logo

## Meeting #3 January 21, 2022 - 12:30

### Participants
Ghaith Chrit, James Partsafas, Christina Darstbanian, Divleen Kaur Ahluwalia, Sriram Kanagalingham, Tony Yang, Jan Mikhail Alexei Ong

### -Sprint 1 completed-

### Branch naming convention
- Format: [issue id]-[action]-[subject]-[specification]
- Ex: 13-add-readme-description

### Issue title naming convention
- User stories: As a <user, admin, visitor>, I want to be able to <do something>
- Regular issue ex: Add database column for user credit card
- Be more specific with issue description, 1 pull request per issue

### Features
1. Browsing items
    - User login/register: admin/normal user
    - Add products (admin)
    - Look through the products, should be able to browse by category
    - Check a product’s details
    - *Anybody can browse by category without login
2. Adding products to the cart
    - Add a product to the cart, the user should be able to set the number of products to buy (normal user)
    - Change the quantity of a product in the cart (normal user)
    - Remove a product from the cart (normal user)
    - *User must login before adding to cart
    - *Admin cannot buy
3. Checking out
    - Add a payment method (dummy card) (normal user)
    - Check the subtotal (+tax, shipping fee) (normal user)
    - Place an order (normal user)
    - View the current orders (normal user)
    - Cancel and order (normal user)
    - *Normal users can view their past orders

### New issues
- Create base website (#26): James
- Host the website (#27): Christina and Ghaith
- Change core features in readme.md (#28): Sriram

### Modifications
- Purchase items (#11) : Sprint 2 -> Sprint 3
- Use Docker for containers
- Team Leader (Scrum Master): Ghaith Chrit
- Local/session storage for cart?

***

## Meeting #4 January 28, 2022 - 12:30 pm
**Participants**
Ghaith Chrit, James Partsafas, Christina Darstbanian, Divleen Kaur Ahluwalia, Sriram Kanagalingham, Tony Yang, Jan Mikhail Alexei Ong
 
### Requirements Needed for Front End 
* Implementation of the chosen front-end style, design and structure.
* Display homepage, product page, login page and error page.
* Having a special page for admin and display the cart. 
* Implement the user authentication.

### Requirements Needed for Back End
* Implement the back end functionalities of login page,cart.
* Implement the user authentication

### Requirements Needed for Database
* Adding a user table to database.

Additionally discussed about testing cases.

### Task division 
* Front end related tasks will be divided among front end developers 
* Back end related tasks will be divided among Back end developers 

### New issues
* Allow visitor to browse product lists #40
* Add User Table to Database #48
* Add User authentication to backend #49
* Add Test Running on PR #50


### Assignment due by next meeting:
Finish both front and back-end implementation of homepage, login page, authentication.


***

## Meeting #5 February 04, 2022 - 06:45 pm
**Participants**
Ghaith Chrit, James Partsafas, Christina Darstbanian, Divleen Kaur Ahluwalia, Sriram Kanagalingham, Tony Yang, Jan Mikhail Alexei Ong

### New Issues
- Tasks and child stories need to be linked to the epic story.
- Stories/Substories need to list down tasks.
- Stories need prioritization and risk analysis.
- Title of commits needs the issue number.
- To add logout page.

### Backend Updates
- Forms still have errors
- Add product has been implemented
- User database is finished
- Registration and login page are working

### Frontend Updates
- Navbar and footer to be finished
- Aisles page almost done
- Sort by sub-category not yet implemented
- Product page is implemented, not yet designed, some buttons to be fixed
- Frontend registration and login page are almost done
- Homepage skeleton done, graphics to be finished

### Things to do
- Admin page
- Cart page
- Continuous integration

***

## Meeting #6 February 11, 2022 - 06:30 pm
**Participants**
Ghaith Chrit, James Partsafas, Christina Darstbanian, Divleen Kaur Ahluwalia, Sriram Kanagalingham, Tony Yang, Jan Mikhail Alexei Ong

### New Issues
- Product titles cause a crash if too long
- Docker container is not accepting the postgres package (Only applies to Tony Yang)
- Admin can use the add to Cart button

### Backend Updates
- Add cart feature has been implemented
- User Authentication story is complete and closed

### Frontend Updates
- Product pages are finished
- Homepage styling needs to be approved 

### Things to do
- Make a character limit for Product Titles
- Product pages styling need to be done
- Assist Tony to access the database
- List pages styling needs to be done
- Home pages styling needs to be done

***

## Meeting #7 February 18, 2022 - 07:15 pm
**Participants**
Ghaith Chrit, James Partsafas, Christina Darstbanian, Divleen Kaur Ahluwalia, Sriram Kanagalingham, Tony Yang, Jan Mikhail Alexei Ong

### Task Breakdown for front-end
- Custom page for reverb object (DB entry)
   * Jan Mikhail Alexei Ong
- Add disclaimer to the footer 
   * Jan Mikhail Alexei Ong
- Cart page: add controls, buy button and input fields for payment details, etc.  
   * Christina Darstbanian
- Orders page for users to see/delete their orders 
   * Ghaith Chrit
- Bug fix for the details button 
   * Christina Darstbanian
   * Jan Mikhail Alexei Ong

### Task Breakdown for back-end
- Track purchases 
   * James Partsafas
- See/delete user orders 
   * Sriram Kanagalingham

### Additional Tasks Breakdown
- Architecture Diagram 
   * Tony Yang
   * Divleen Kaur Ahluwalia

### Additional Requirements
* Write tests
* Code cleanup

### Extra Feature Choices
* **Option 1**: Search functionality - implement extra sorting (search and filter by price, product etc.)
* **Option 2**: Return item functionality - implement admin page to reveal and approve returns with deadline (with form)

### Potential Features
* Functionality to allow the admin to modify user orders

### Tentative Tasks for Next Week
* Start writing tests 

***

## Meeting #8 February 25, 2022 - 06:50 pm
**Participants**
Ghaith Chrit, James Partsafas, Christina Darstbanian, Divleen Kaur Ahluwalia, Sriram Kanagalingham, Tony Yang, Jan Mikhail Alexei Ong

### New feature for sprint 4
- Fuzzy search functionality (Confirmed with TA)
- Create corresponding user stories during the current sprint (3)

### Completed Tasks
- [x] Set up the backend to track purchases (James)

### Important Tasks
- Finish architecture diagram during March break

### Updates
- Changed tables for issue #93

***

## Meeting #9 March 4, 2022 - 05:45 pm
**Participants**
Ghaith Chrit, James Partsafas, Christina Darstbanian, Divleen Kaur Ahluwalia, Sriram Kanagalingham, Tony Yang, Jan Mikhail Alexei Ong

### Completed Tasks
- [x] cart page completed functionality
- [x] orders page completed functionality

### Incomplete tasks
- style of cart page
- block diagram needs to be verified 
- updating the links of header/footer
- cleaning code and removing comments

***

## Meeting #10 March 11, 2022 - 07:30 pm
**Participants**
Ghaith Chrit, James Partsafas, Christina Darstbanian, Divleen Kaur Ahluwalia, Sriram Kanagalingham, Tony Yang, Jan Mikhail Alexei Ong

### Updates
- Finished and uploaded architecture diagram
- Cart page and footer almost done, to be completed this weekend
- Created issues for search functionality
- BUG for login and register error messages displaying at wrong place

***

## Meeting #11 March 20, 2022 - 07:00 pm
**Participants**
Ghaith Chrit, James Partsafas, Christina Darstbanian, Divleen Kaur Ahluwalia, Sriram Kanagalingham, Tony Yang, Jan Mikhail Alexei Ong

### Updates
- Backend logic done

### New Tasks
- Backend logic tests
- New controller to be added in the architecture diagram
- Style guide in the wiki

***

## Meeting #12 March 25, 2022 - 07:30 pm
**Participants**
Ghaith Chrit, James Partsafas, Christina Darstbanian, Divleen Kaur Ahluwalia, Sriram Kanagalingham, Tony Yang, Jan Mikhail Alexei Ong

### Updates
- Backend for search functionality is done

### To-do
- Implement frontend for search functionality
- Implement search bar (header)
- Finish polishing code to adhere to conventions

### Presentation
- intro, motivation/need/how to make money Christina
- non functional requirements Christina
- 2 people on architecture Divleen
- frameworks used/challenges with them Divleen
- demo James
- lessons learned/conclusion James

### Report
- summary, velocity christina
- architecture, Infrastructure (describe frameworks used) divleen
- Name conventions + code jan
- testing ghaith
- static analysis james

***

## Meeting #13 April 3, 2022 - 10:00 am
**Participants**
Ghaith Chrit, James Partsafas, Christina Darstbanian, Divleen Kaur Ahluwalia, Sriram Kanagalingham, Tony Yang, Jan Mikhail Alexei Ong

### Updates
- Presentation slides for frameworks and architecture are done

### To-do
- Architecture and Infrastructure (Report): Divleen
- Velocity (Report), Presentation slides: Christina
- Testing (Report): Ghaith
- Frontend search: Tony

***

## Meeting Minute Contributors

This is to keep track of those who documented the meeting minutes.
- Meeting Minutes Number 1: James Partsafas
- Meeting Minutes Number 2: Ghaith Chrit
- Meeting Minutes Number 3: Tony Yang
- Meeting Minutes Number 4: Christina Darstbanian
- Meeting Minutes Number 5: Jan Mikhail Alexei Ong
- Meeting Minutes Number 6: Sriram Kanagalingham
- Meeting Minutes Number 7: Divleen Kaur Ahluwalia
- Meeting Minutes Number 8: Tony Yang
- Meeting Minutes Number 9: Christina Darstbanian
- Meeting Minutes Number 10: Tony Yang
- Meeting Minutes Number 11: Jan Mikhail Alexei Ong
- Meeting Minutes Number 12: Tony Yang
- Meeting Minutes Number 13: Divleen Kaur Ahluwalia