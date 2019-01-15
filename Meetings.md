## How to plan a meeting:

- open an issue with [this template](https://github.com/dragorhast/submission/issues/new?labels=meeting&title=[date]%20-%20topic)
- list the items you want to address
- if meeting with manager, send status report with any of the following:
  - description of work done
  - details of internal meetings that happened since the last manager meeting
  - potential issues or questions
  - next milestones
- tag the people you want to include
- after the meeting, add the notes to this document

"A successful meeting is one that, once it concludes, need not ever happen again."

## Past Meetings

#### 01/10/18 

- wrote down social preferences
- decided on plan for saturday MVP

#### 28/09/18 [All excluding Zac]

- talked about plans
- got everyone on same page
- initialized the git repo
- talked about project structure and team
- built some social structure

#### 06/10/18 - Alex house few hours [All excluding Zac and Matt]

**brainstorm graphs** : https://drive.google.com/file/d/196pmsdbEhEDNhgbd9SdgolZfmPjQq1KD/view

- Got everyone set up with git hub
- Got everyone set up with visual studio code and live share coding
- Chatted about git flow
    - have one main that is working then do branches off of that
    - main branch constantly working then just take features off of it and things
    - make lots of little commits if needed but then later on squash them down to just what people actually care about
    - Naming is really important
    - Branch naming doesn’t really matter, pull request name does matter
- went through stage 1 requirement specs
    - Based on stage 1 created issues in git hub and attached them to the the milestones
- Assigned tasks and ownership to people
    - Discussed how every section/task/part needs someone to have “ownership” where everyone can contribute but that person has final say and responsibility falls on to them.
    - Writing report
        - Alex
    - Specifications + Requirements
        - Seb - Full specifications issues #9 - 
        - Sean - System section
        - Seb - UML
    - Risk Analysis
        - Nathan
    - Project Decision + Planning
        - Alex 
        - Most decisions have already been made so its just a case of writing down
    - Costing
        - Nathan
    - Usability Testing
        - Waiting until mockups are finished then decide
- Created basic architecture overview drawing
- Put all ideas from brainstorm into projects ideas kanban board

#### 08/10/18 - requirements planning [All excluding Zac and Matt] an hour

- decided on system requirements with moscow
- talked about CI and moving repo
- talked about Student equipment fund

#### 25/10/18 - quick update

- reviewed code of conduct
- talked about [TDD](https://en.wikipedia.org/wiki/Test-driven_development) for technical correctness, [BDD](https://en.wikipedia.org/wiki/Behavior-driven_development) for behavioral correctness
- agreed on terminology
- What method is going to be used for picking up the bike
  - QR code
  - pin code entry
- How is the report issue actually work on the app
  - report issue button, with a dropdown listing x most recent reservations prioritised, or the option to enter one
  - user writes some details, and optionally picks the associated issue
- How does admin operate the app for reports? 
- Linking to terminology, how are we referring to each part of the system? 

#### 1/11/18 - First manager meeting [all except Matt]

- spoke to manager
- got pamphlet

#### 8/11/18 - Compile report [all except Matt]

- status update on everyone's progress
- started compiling the report
- finalized a number of sections
- starting thinking about names

#### 15/11/18 [Sean + Alex]
- Alex plans to neaten up server with returns wrappers so that everything is easy to read
- All JSend.FAIL messages should be inside data.messages
- discussed how the firebaseUID is not verified and must plan how to verify in future
- got the fakebike run.py file working on Sean’s computer to create 4 fake bikes
- 3 endpoints currently being hit by app are
  - POST   - /bikes/${bikeID}/rentals
  - GET    - /users/me/rentals/current
  - DELETE - /users/me/rentals/current
- some changes are to be made to the rentals end points
    - added information required
        - pick_up_point  <— location the bike was picked up from (either stored in rental table / calculated)
        - rental_active  <— calculated from RentalManager
        - current_pick_up_point  <— will be empty if current bike is not currently inside a pickup point. If it is empty then the app will not render the return bike button. As we add the feature to drop off anywhere then the return bike button will be viewable at all times
        - distance_travelled   <— not necessary right now but cool

#### 15/11/18 [Sean, Alex, Nathan, Frazer, Seb]
- discussed the bike’s 6 digit id
    - every bike will have a 6 digit hexidec id and that id will be the first 6 digits of the bike’s primary_key (the hexidec code used for cryptography with the bike’s computer)
    - the bike(s) endpoints must be able to accept the 6 digit ID (decision must be made if they can also accept the full primary_key as well)
- decided that the current rental page will display
    - cost accumulated so far
    - how long the bike has been rented for
    - where the bike was collected from
    - button to return bike (if rental_active and current_pick_up_point is returned)
- Before deadline we will focus on
    - issues (general + bike)
    - payments
    - list pickup locations
        - if possible in time also get pickup locations on to a map view
- What will not be a focus
  - Reservations
  - Admin dashboard