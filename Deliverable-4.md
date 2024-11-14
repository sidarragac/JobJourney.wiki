- [1. Project requirements](#1-project-requirements)
- [2. Infographic](#2-infographic)
- [3. System design](#3-system-design)
  - [3.1. Deployment Diagram](#31-deployment-diagram)
  - [3.2. Component Diagram](#32-component-diagram)
  - [3.3. Data Model](#33-data-model)
- [4. Usability analysis](#4-usability-analysis)
- [5. Future work](#5-future-work)
- [6. Repository](#6-repository)
- [7. Video](#7-video)

# 1. Project requirements
<table>
    <tr>
        <th>Requirement identifier</th>
        <th>Requirement</th>
        <th>Developed</th>
    </tr>
    <tr>
        <td>FR01</td>
        <td>If there's a new user, The JobJourney web application shall provide the user with the ability to register using a form.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>FR02</td>
        <td>The JobJourney web application should provide the user with the ability to login in their account to access their process in roadmaps.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>FR03</td>
        <td>The roadmap system shall provide the user with the ability to register their specific interests and objectives.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>FR04</td>
        <td>The roadmap system shall use LLM models to create a roadmap based on the given objectives and interest of the user.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>FR05 (OLD)</td>
        <td>The roadmap system should add to the roadmap job suggestions the user can take on each step.</td>
        <td>No</td>
    </tr>
    <tr>
        <td>FR05 (NEW)</td>
        <td>The roadmap system shall ensure complete visualization of the provided information of LLM model</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>FR06</td>
        <td>The roadmap system should provide the user with the ability to mark a step as a completed.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>FR07 (OLD)</td>
        <td>The roadmap system could provide the user with the ability to request updates on some steps of the roadmaps.</td>
        <td>No</td>
    </tr>
    <tr>
        <td>FR07 (NEW)</td>
        <td>The roadmap system could provide the user with the ability to delete a roadmap.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>FR08 (OLD)</td>
        <td>The data-analisys system should display by areas of interest, the roadmap completion of other users if and only if they are similar to the user's interest.</td>
        <td>No</td>
    </tr>
    <tr>
        <td>FR08 (NEW)</td>
        <td>The data-analisys system should display the roadmaps of other users priorized by same interests and city.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>FR09</td>
        <td>The roadmap system could bring recommendations based on every specific goal.</td>
        <td>No</td>
    </tr>
    <tr>
        <td>FR10</td>
        <td>The data-analisys system should allow to visualize other users roadmaps and progress by filtering some pre-established categories.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>FR11 (OLD)</td>
        <td>The roadmap system could provide the user with the ability to build different roadmaps that shows different ways to reach the same goal.</td>
        <td>No</td>
    </tr>
    <tr>
        <td>FR11 (NEW)</td>
        <td>The roadmap system could provide the user with the ability to build different roadmaps.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>FR12</td>
        <td>The JobJourney web application should bring the user categories to distinguish the the different roadmaps the users request.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>FR13</td>
        <td>The JobJourney web application could be able to use the Google OAuth tool to register and log in.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>FR14</td>
        <td>The roadmap system could use webscrapping tecniques to bring information regarding the user's proposed goal.</td>
        <td>No</td>
    </tr>
    <tr>
        <td>FR15</td>
        <td>The roadmap system could allow the user to clone other users roadmap in order to complete it themselves.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>FR16 (NEW)</td>
        <td>The JobJourney web application should allow users to like a roadmap.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>FR17 (NEW)</td>
        <td>The web application should allow the user to select the language of the information displayed.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>FR18 (NEW)</td>
        <td>The JobJourney web application could allow users to provide links to their social networks, update their profile picture and change their interests.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>NFR1</td>
        <td>The JobJourney web application should be user-friendly, creating a simple UI that explicitly shows where is the user standing at and implementing well labeled buttons.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>NFR2 (OLD)</td>
        <td>The JobJourney web application should be fast preventing the usage of large animations or heavy files.</td>
        <td>No</td>
    </tr>
    <tr>
        <td>NFR2 (NEW)</td>
        <td>The JobJourney web application should have an intuitive navigation system and navigation bar allowing users to access any page within 3 clicks or less.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>NFR3</td>
        <td>The JobJourney web application should guarantee that the password created by the user is secure by verifying that it has at least one capital letter, one symbol, one number and more than 8 characters.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>NFR4</td>
        <td>The roadmap system should allow the user to visualize the progress of a roadmap.</td>
        <td>Yes</td>
    </tr>
</table>

# 2. Infographic
![Green Illustrative Building Relationships with Customers Infographic](https://github.com/user-attachments/assets/62d19354-405b-40da-848c-2880461049d7)


# 3. System design

## 3.1. Deployment Diagram
![DiagramasArqP1-Modelo de Despliegue drawio](https://github.com/user-attachments/assets/7ad7d81d-c41f-442c-aa41-805466293268)

## 3.2. Component Diagram
![DiagramasArqP1-Diagrama de Componentes drawio](https://github.com/user-attachments/assets/38be945b-e8eb-4142-a82f-d1a54ed3e704)

## 3.3. Data Model
![Data model](https://github.com/user-attachments/assets/284eab14-9240-4662-9723-515a4e251c63)

# 4. Usability analysis
<table>
    <tr>
        <th>Comment/Observation</th>
        <th>Possible improvement action</th>
        <th>Improvement implementation</th>
    </tr>
    <tr>
        <td>Too much text in screen when showing the roadmap.</td>
        <td>Using modals may help not stacking a bunch of text in the screen at the same time. A modal for each step containing the checkpoints, study material and job suggestion.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>Brief explanation could be added in the interest selection form, to inform the user the purpose of selecting the interests.</td>
        <td>Add a description in the interest selection form mentioning the purpose of the selected interests.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>Register form camps delete after making a mistake, it’s tedious to fill it in all over again.</td>
        <td>Send back the data that the user already entered back to the template so it´s pre filled when the user retries to fill the form. Adding a visual indicator showing that the password and password confirmation match may also be helpful.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>The whole web app looks monochrome, black and white.</td>
        <td>Add blue titles and headers according to the selected color palette. Adding some unique color to each interest and display it (in a tag) when showing a list of roadmaps can make the explore section, analytics and user profile look more colorful.</td>
        <td>Yes</td>
    </tr>
</table>

# 5. Future work
Although the roadmaps provide recommended studying material, there is no way to validate that the person is actually using it and fulfilling what the checkpoints say. A way to validate that the person is actually completing what the checkpoint suggests could be implemented. Either by connecting JobJourney to educational applications that provide certification or allowing users to upload certificates to their profile to validate roadmaps.

The job suggestions provided in each step of the roadmap aren´t very specific. Taking into account that the product owner already works with real vacancies of multiple companies, every step of a roadmap could have a real job that the person could apply to. Even better, implementing a way to give people access to a list of real vacancies after completinmg each step.

# 6. Repository
[JobJourney - Repository](https://github.com/sidarragac/JobJourney)
# 7. Video
[JobJourney - Deliverable 4 Video](https://youtu.be/uMy2189TVzk)