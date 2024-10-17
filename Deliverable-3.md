- [1. Architecture \& Data](#1-architecture--data)
  - [1.1. Deployment Diagram](#11-deployment-diagram)
  - [1.2. Component Diagram](#12-component-diagram)
  - [1.3. Data Model](#13-data-model)
- [2. Corporate Image](#2-corporate-image)
- [3. Repository](#3-repository)
- [4. Video](#4-video)

# 1. Architecture & Data
## 1.1. Deployment Diagram
![DiagramasArqP1-Modelo de Despliegue drawio](https://github.com/user-attachments/assets/7ad7d81d-c41f-442c-aa41-805466293268)
* No changes done.
## 1.2. Component Diagram
![DiagramasArqP1-Diagrama de Componentes](https://github.com/user-attachments/assets/01bb0d69-5aad-4f1a-875a-a030f03ec4f5)
* Added _Like a roadmap_ function to roadmap module. Developed during this sprint.
* Added _View profile_ function to account module. Developed during this sprint.
* Added _Add social media_ and _Add profile picture_ functions to account module. Will be developed during the next sprint.
## 1.3. Data Model
![DataModelUpdated](https://github.com/user-attachments/assets/e86881fc-e3ad-4499-83e0-e28cf806508b)
* Added _embeddings_ field to Roadmap model, to keep the embeddings of each roadmap's objective.
* Added _colors_ field to Interest model, to keep an standart representative color for each interest.
<h1>Data Dictionary</h1>

<h2>User</h2>
<table>
  <tr>
    <th>Column</th>
    <th>Data Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>idUser</td>
    <td>int (NN)</td>
    <td>Primary key, unique identifier for each user.</td>
  </tr>
  <tr>
    <td>username</td>
    <td>string (NN)</td>
    <td>Username of the user.</td>
  </tr>
  <tr>
    <td>password</td>
    <td>string (NN)</td>
    <td>Encrypted password for authentication.</td>
  </tr>
  <tr>
    <td>email</td>
    <td>email (NN)</td>
    <td>User’s email address.</td>
  </tr>
  <tr>
    <td>city</td>
    <td>string (NN)</td>
    <td>City where the user resides.</td>
  </tr>
  <tr>
    <td>isCompany</td>
    <td>boolean (NN)</td>
    <td>Indicates if the user represents a company.</td>
  </tr>
</table>

<h2>Person</h2>
<table>
  <tr>
    <th>Column</th>
    <th>Data Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>idUser</td>
    <td>int (NN)</td>
    <td>Foreign key referencing User(idUser).</td>
  </tr>
  <tr>
    <td>firstName</td>
    <td>string (NN)</td>
    <td>Person's first name.</td>
  </tr>
  <tr>
    <td>lastName</td>
    <td>string (NN)</td>
    <td>Person's last name.</td>
  </tr>
  <tr>
    <td>dateOfBirth</td>
    <td>date</td>
    <td>Person's date of birth.</td>
  </tr>
</table>

<h2>Company</h2>
<table>
  <tr>
    <th>Column</th>
    <th>Data Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>idUser</td>
    <td>int (NN)</td>
    <td>Foreign key referencing User(idUser).</td>
  </tr>
  <tr>
    <td>companyName</td>
    <td>string (NN)</td>
    <td>Name of the company the user represents.</td>
  </tr>
</table>

<h2>SocialMedia</h2>
<table>
  <tr>
    <th>Column</th>
    <th>Data Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>idSocialMedia</td>
    <td>int (NN)</td>
    <td>Primary key, unique identifier for each social media platform.</td>
  </tr>
  <tr>
    <td>name</td>
    <td>string (NN)</td>
    <td>Name of the social media platform.</td>
  </tr>
</table>

<h2>UserSocialMedia</h2>
<table>
  <tr>
    <th>Column</th>
    <th>Data Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>idUserSocialMedia</td>
    <td>int (NN)</td>
    <td>Primary key, unique identifier for each user-social media relationship.</td>
  </tr>
  <tr>
    <td>link</td>
    <td>string</td>
    <td>Link to the user's profile on the respective social media platform.</td>
  </tr>
  <tr>
    <td>idUser</td>
    <td>int (NN)</td>
    <td>Foreign key referencing User(idUser).</td>
  </tr>
  <tr>
    <td>idSocialMedia</td>
    <td>int (NN)</td>
    <td>Foreign key referencing SocialMedia(idSocialMedia).</td>
  </tr>
</table>

<h2>Roadmap</h2>
<table>
  <tr>
    <th>Column</th>
    <th>Data Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>idRoadmap</td>
    <td>int (NN)</td>
    <td>Primary key, unique identifier for each roadmap.</td>
  </tr>
  <tr>
    <td>mainGoal</td>
    <td>string</td>
    <td>Description of the main goal of the roadmap.</td>
  </tr>
  <tr>
    <td>content</td>
    <td>json</td>
    <td>JSON-structured content for the roadmap.</td>
  </tr>
  <tr>
    <td>completionPercentage</td>
    <td>float</td>
    <td>Percentage of the roadmap that has been completed.</td>
  </tr>
  <tr>
    <td>numberOfLikes</td>
    <td>int</td>
    <td>Number of likes the roadmap has received.</td>
  </tr>
  <tr>
    <td>idUser</td>
    <td>int (NN)</td>
    <td>Foreign key referencing User(idUser) (creator of the roadmap).</td>
  </tr>
  <tr>
    <td>idInterest</td>
    <td>int (NN)</td>
    <td>Foreign key referencing Interest(idInterest) (category or topic).</td>
  </tr>
  <tr>
    <td>embedding</td>
    <td>binary</td>
    <td>Binary data for roadmap's objective.</td>
  </tr>
</table>

<h2>LikeRoadmap</h2>
<table>
  <tr>
    <th>Column</th>
    <th>Data Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>idLikeRoadmap</td>
    <td>int (NN)</td>
    <td>Primary key, unique identifier for each roadmap like.</td>
  </tr>
  <tr>
    <td>idUser</td>
    <td>int (NN)</td>
    <td>Foreign key referencing Person(idUser) (who liked the roadmap).</td>
  </tr>
  <tr>
    <td>idRoadmap</td>
    <td>int (NN)</td>
    <td>Foreign key referencing Roadmap(idRoadmap).</td>
  </tr>
</table>

<h2>Interest</h2>
<table>
  <tr>
    <th>Column</th>
    <th>Data Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>idInterest</td>
    <td>int (NN)</td>
    <td>Primary key, unique identifier for each interest.</td>
  </tr>
  <tr>
    <td>name</td>
    <td>string (NN)</td>
    <td>Name of the interest.</td>
  </tr>
  <tr>
    <td>description</td>
    <td>string</td>
    <td>Description of the interest category.</td>
  </tr>
</table>

<h2>UserInterest</h2>
<table>
  <tr>
    <th>Column</th>
    <th>Data Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>idUserInterest</td>
    <td>int (NN)</td>
    <td>Primary key, unique identifier for each user-interest relationship.</td>
  </tr>
  <tr>
    <td>idInterest</td>
    <td>int (NN)</td>
    <td>Foreign key referencing Interest(idInterest).</td>
  </tr>
  <tr>
    <td>idUser</td>
    <td>int (NN)</td>
    <td>Foreign key referencing User(idUser).</td>
  </tr>
</table>

<h2>Checkpoint</h2>
<table>
  <tr>
    <th>Column</th>
    <th>Data Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>idCheckpoint</td>
    <td>int (NN)</td>
    <td>Primary key, unique identifier for each checkpoint.</td>
  </tr>
  <tr>
    <td>numberOfCheckpoint</td>
    <td>int (NN)</td>
    <td>Numerical order of the checkpoint within the roadmap.</td>
  </tr>
  <tr>
    <td>idRoadmap</td>
    <td>int (NN)</td>
    <td>Foreign key referencing Roadmap(idRoadmap).</td>
  </tr>
  <tr>
    <td>completed</td>
    <td>boolean</td>
    <td>Indicates if the checkpoint has been completed.</td>
  </tr>
</table>

# 2. Corporate Image
* ISOTIPO
![logo](https://github.com/user-attachments/assets/4736c10f-0501-408d-a0ba-53dc3a54fb6f)

* Color Palette
https://coolors.co/palette/0d1b2a-1b263b-415a77-778da9-e0e1dd

* Slogan
<p><i>JobJourney: The journey to your dream job.</i></p>

* Screenshots
![image](https://github.com/user-attachments/assets/3198f4c7-fe67-469b-84b9-736e0e3a4c2e)

![image](https://github.com/user-attachments/assets/949d9df6-58ad-43be-87b7-951f9d276abb)

![image](https://github.com/user-attachments/assets/e1ec0f1e-8ae2-46ca-81a3-b692d703494b)

![image](https://github.com/user-attachments/assets/efbd0757-90f9-4a8a-b978-9086e2a1a5c8)

![image](https://github.com/user-attachments/assets/aaa03009-cd7f-489c-bd51-e19ca091c171)

![image](https://github.com/user-attachments/assets/470581b3-bdc7-471d-b372-11e1a31b6eae)

![imagen](https://github.com/user-attachments/assets/00dace38-d412-4805-abf2-bcfb487d441c)
# 3. Repository
[JobJourney - Repository](https://github.com/sidarragac/JobJourney)
# 4. Video
[JobJourney - Deliverable 3 video](https://youtu.be/Ak5td71fV7M)