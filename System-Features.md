###  4 Features
![faculty use case diagram](https://user-images.githubusercontent.com/32789734/68206185-e40e8680-ffed-11e9-8a63-720a4d002183.png)
![Calendar use case diagram](https://user-images.githubusercontent.com/32789734/68206211-fe486480-ffed-11e9-9b37-844faa83f65a.png)


### 4.1 Faculty page

 FAP1


    As Student I want to click on faculty menu item, So I can see the list of all lecturers
    
    Acceptance Criteria:
    
    * when I click on "Faculty" item in the navbar a list of lecturers is opened and listed with their Name, Postition and Image
    * list of lecturers is divided by the rows
    * on the one row there is 4 lecturers
    * lectures represented by their image, name, position
    * Image if forming rectangle and at the bottom of image is name, position
    * image,name, position, must be clickable
    * image size 163x200 px
    * image must be visible, and not be under name and position of the lecturer

FAP2 


    As Student I want to click on lecturers images or name So I can see the biography, their contacts location, 
    given lectures and areas of study
    
    Acceptance Criteria:
 
    * After FAP1 is finished
    * when I click on lecturer on "Faculty" page, a lecturer description is opened(with image, contacts, location, 
      biography, given lectures, publications, areas of study
    * when page is loaded image must be on the left side and contacts on the right
    * image size is 163x200 px
    * contacts contains (number, email, office location)
    * After Image and contacts goes Biography, Publications, Given Courses


### 4.2 Calendar


CAL1


    As student I want to click on academic calendar menu item in navbar So I can be redirected to academic calendar
    
    Acceptance Criteria:
    a) When I click on Calendar -> Academic calendar menu item in navbar, I can see academic calendar of the University 
    b) when I click on Academic calendar I am redirected 
       http://iaau.edu.kg/view/public/pages/page.xhtml;jsessionid=TCIdhbOa1D1eOGAldtBqN1i_kOX5KHgKE593l4n.sites?id=281

CAL2


    As student I want to click on Calendar -> Schedule of lectures So I can see the schedule of lectures
    
    Acceptance Criteria:
    a) when I click on Schedule of lectures page I can see schedule of lectures of all courses
    b) When user clicks link "Schedule of lectures" on the navbar
    c) He will be forwarded to "Schedule of Lectures" page
    d) When page is loaded, user can see Google
       Sheets Link of the doc

CAL3


    As student I want to click on Calendar -> Midterm Schedule So I can can see the schedule of the closest midterm

    Acceptance Criteria:
    a) when I click on the Midterm Schedule I can see the schedule of Midterm Exams that will be in the near future
    b) Schedule must be represented as a Google sheet document to the user, and look like table
    c) first column of the table must be date(data of the exam dd/mm/yyyy format)
    d) 2nd column courses(which subject exam will be
    e) 3rd column time(at which time exams start)
    f) 4th column group(which group will attend the exam)
    g) 5th column instructors (names of lecturers who will stop and punish those who will cheat

CAL4


    As student I want to click on Calendar -> Finals Schedule So I can can see the schedule of the closest Final exam

    Acceptance Criteria:
    a) when I click on the Finals Schedule I can see the schedule of Final Exams that will be in the near future
    b) same as CAL3 but for Final exams

### 4.2 Department
![]()
DEP1


    As a user I want to view the news So I can keep up to date with the university

    Acceptance Criteria:

    a) When I click on Department -> News menu item in navbar, I can see boxes with news or  events in 
       university.
    b) When I click on Department -> News menu item in navbar, In every box the Date of event with related 
       picture 
       appear.
    c) When I click on Department -> News menu item in navbar, In every box the Title and Description of every 
       event is written.
    d) When I click on Department -> News menu item in navbar, in every box the meet point of event is 
       specified.

DEP2


    As a user I want to click on the "Info" menu item So I can read "What is Computer Science?"

    a)When I click on Department -> Info item in navbar, I can see information about impact of new technology on human life.
    b)When I click on Department -> Info item in navbar, I can see first picture on the left about computer science..
    c)When I click on Department -> Info item in navbar, I can see the information about courses in Computer Science Department.
    d)When I click on Department -> Info item in navbar, I can see second picture on the right.

