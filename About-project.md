# Project COM-FRONT
        
### Description
Website of Computer Science department of Ala-Too International University. The website contains information about CS department, Bachelor and Master degrees, academic calendar and department news, also it has links to AIU main website.
Students can get all up-to-date information in one place fast and easy!

### Technologies being used:
* [HTML](https://en.wikipedia.org/wiki/HTML)
* [CSS](https://en.wikipedia.org/wiki/Cascading_Style_Sheets)
* [JavaScript](https://en.wikipedia.org/wiki/JavaScript) ([JQuery](https://en.wikipedia.org/wiki/JQuery))

### Team
- Project Manager - Nasip Salmakhunov
- Team Lead - Baisalbek Daniiarov
- UX/UI designer - Aidarbek Zamirbekov
- Front-End developer - Abdraim Kenenbaev
- Front-End developer - Ildar Saifulin
- Front-End developer - Islam Murtazaev
- QA engineer - Timur Zhusuev
- QA engineer - Abdrakhman Niyazahunov
- DevOps engineer - Azatbek Kanybekov

### Useful Links:
* [Project dashboard](https://trello.com/b/fLFkaMVy/com-soft)
* [Deployed demo application](https://xbaysal11.github.io/com-front/)
* [Design mockups](https://www.figma.com/file/L6LKuaaWG5xEUfr1GZrICN/Untitled?node-id=38%3A0)

### Developer guide
1. Work only on task that was created in project dashboard, by or on behalf of Project manager.
2. To avoid conflicts while implementing a big feature, follow these steps:
Create a new branch
```
git stash
git pull --rebase  # to get all recent commits
git checkout -b "${Name_of_your_feature}"
git stash pop
git commit -m "${Name_of_your_feature} ${commit_message}"
```
After you have done working on your feature, push your branch to origin
```
git push origin "${Name_of_your_feature}"
```
and create a Pull request assigning a teammate and sending him a message so that he could review your changes and merge them to production branch.
[Read more on this approach at gitflow article...](https://datasift.github.io/gitflow/IntroducingGitFlow.html)
