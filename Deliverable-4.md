# 1. Project requirements
<table>
<tr>
<th>Requirement identifier</th>
<th>Requirement</th>
<th>Developed</th>
</tr>
</table>

# 2. Infographic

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