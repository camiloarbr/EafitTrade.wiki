# 1. Project requirements
| Requirement Identifier                     | Requirement Description                                                                                          | Developed (Yes / No) | Sprint |
|-------------------------------------------|------------------------------------------------------------------------------------------------------------------|-----------------------|--------|
| FN-3 – Add Products                        | The system shall provide the user with the ability to list products or services with a name, price, description, and images. | Yes                   | 1      |
| FN-4 – Edit Products                       | The system shall provide the user with the ability to modify the details of listed products.                     | Yes                   | 1      |
| FN-5 – Delete Products                     | The system shall provide the user with the ability to remove products when they are no longer available.         | Yes                   | 1      |
| FN-7 – Register User                       | The system should provide the user with the ability to register in the application as a student, professor, or staff member. | Yes                   | 1      |
| FN-8 – Login User                          | The system should provide the user with the ability to access the application via institutional email or social media. | Yes                   | 1      |
| FN-11 – Leave Review                       | The system should provide the user with the ability to leave reviews on products.                                | Yes                   | 1      |
| FN-12 – Rate Products                      | The system should provide the user with the ability to rate products using a star rating system.                 | Yes                   | 1      |
| FN-13 – Save Favorites                     | The system could provide the user with the ability to save products to a favorites list for easy access later.   | Yes                   | 1      |
| FN-1 – Create Profile                      | The system shall provide the user with the ability to create a profile with name, image, slogan, description and schedule. | Yes            | 2      |
| FN-2 – Edit Profile                        | The system shall provide the user with the ability to edit their profile and save the changes.                   | Yes                   | 2      |
| FN-6 – Search Products                     | The system shall provide the user with the ability to search for products or services using tittle.              | Yes                   | 2      |
| FN-9 – Filter Products                     | The system should provide the user with the ability to filter products by category and price.                    | Yes                   | 2      |
| FN-10 – Display Profiles                   | The system should provide the user with the ability to display their profile page with information and listed products (if applicable). | Yes | 2      |
| FN-14 – Display Most Seen Profiles         | The system could provide the user with the ability to view a top of the most visited seller profiles.            | Yes                   | 3      |
| FN-15 – Intelligent Chatbot Search Integration | The system could provide the user with the ability to search for products using a chatbot that interprets natural language queries. | Yes | 3      |
| FN-16 – Contact Sellers                    | The system could provide users with the ability to contact sellers directly through the app using WhatsApp.      | Yes                   | 3      |
| FN-17 – Display Public Visits              | The system could provide the user with the ability to view the number of views a seller's profile has had.       | Yes                   | 3      |

| Requirement Identifier | Requirement Description                                                                                         | Developed (Yes / No) | Sprint |
|------------------------|------------------------------------------------------------------------------------------------------------------|-----------------------|--------|
| NFR-01 – Authentication Security       | The system shall authenticate users before allowing access to protected features such as profile creation and product management.         | Yes                   | 4      |
| NFR-02 – Form Validation               | The system shall validate all user inputs on both client and server sides to ensure data integrity.                                       | Yes                   | 4      |
| NFR-03 – CSRF Protection               | The system shall protect against Cross-Site Request Forgery attacks by implementing secure token validation for all forms.                | Yes                   | 4      |
| NFR-04 – Session Management            | The system shall maintain secure user sessions with encrypted cookies and proper session storage.                                         | Yes                   | 4      |
| NFR-05 – File Upload Security          | The system shall handle image uploads securely by validating file types and storing them in a protected media directory.                  | Yes                   | 4      |
| NFR-06 – Responsive Design             | The system shall provide a responsive interface that adapts to different screen sizes and devices.                                        | Yes                   | 4      |
| NFR-07 – User Feedback                 | The system shall provide immediate feedback to users through status messages for all major actions.                                       | Yes                   | 4      |
| NFR-08 – Static File Management        | The system shall serve static files efficiently using whitenoise for optimal performance.                                                 | Yes                   | 4      |


# 2 System design
## 2.1 Deployment View
![image](https://github.com/user-attachments/assets/560bb636-c435-48b2-9ff0-443afb7237b0)

## 2.2 Implementation View
![image](https://github.com/user-attachments/assets/82846cb4-1f6b-4fe5-95ca-f91f81492355)

## 2.3 Data model
![image](https://github.com/user-attachments/assets/bd2b94e6-e69d-4d8e-a123-d52b926ac03e)

# 3. Usability analysis

| Comment / Observation | Possible improvement action | Improvement implementation (Yes / No) |
|------------------------|-----------------------------|----------------------------------------|
| Al crear un perfil de vendedor, no aparecen mensajes de ayuda o confirmación. | Añadir mensajes claros de ayuda y confirmación en todos los formularios. | Yes |
| Al editar el perfil del vendedor, no se podía agregar o modificar el número de teléfono si no se había puesto inicialmente. | Permitir la edición completa de los campos, incluyendo el número de teléfono. | Yes |
| El calendario en el formulario de perfil no era amigable y su interfaz era poco clara. | Mejorar la interfaz del selector de fecha para que sea más intuitiva y legible. | Yes |
| El botón de búsqueda inteligente solo permitía clic en el texto y no en toda el área azul. | Ampliar la zona activa del botón para que toda el área azul sea clickeable. | Yes |
| En los perfiles públicos de vendedores, el fondo cambia a azul al pasar el mouse, pero en el perfil privado se queda azul. | Hacer que el perfil privado tenga el mismo efecto de cambio de color al pasar el mouse. | Yes |
| El calendario permitía seleccionar cualquier hora. | Restringir el horario del calendario de 6:00 a.m. a 10:00 p.m. únicamente. | Yes |
| Los comentarios mostraban la hora junto con la fecha, y no seguían la zona horaria de Colombia. | Ajustar formato para mostrar solo día, mes y año, y configurar a UTC -5 (Colombia). | Yes |
 

# 4. Repository
See the code [here](https://github.com/camiloarbr/EafitTrade).

# 5. Video

# 6. Project Management 
## 6.1 Backlog
See the backlog [here](https://github.com/users/camiloarbr/projects/1/views/8)

## 6.2 Weekly Meetings
<details>
<summary>Weekly 13</summary>
Wednesday 30/04/2025 9:00pm

1. What did you do last week?
2. What will you do this week?
3. Are there any obstacles?

<details>
<summary>Juan Manuel Zapata</summary>

1. Last week, I paid attention in class and helped plan what we’ll do in Sprint 4. 
2. This week, I’ll be working on Workshop 4.
3. No obstacles at the moment.


</details>

<details>
<summary>Camilo Arbeláez Restrepo</summary>

1.  I participated in class last week and contributed ideas for Sprint 4 planning.
2.  I’m going to focus on completing Workshop 4 this week.
3.  I don’t have any blockers right now.

</details>

<details>
<summary>Jesús David Gómez Ávila</summary>

1. I spent last week in class helping to brainstorm the Sprint 4 tasks.
2. My goal this week is to work on and finish Workshop 4.
3. There are no current issues affecting my work.


</details>
</details>

<details>
<summary>Weekly 14</summary>
Wednesday 07/05/2025 9:00pm

1. What did you do last week?
2. What will you do this week?
3. Are there any obstacles?

<details>
<summary>Juan Manuel Zapata</summary>

1. I worked on Workshop 4 last week.
2. I’ll apply what I learned from Workshop 4 in Sprint 4.
3. No issues at the moment.


</details>

<details>
<summary>Camilo Arbeláez Restrepo</summary>

1. Last week, I completed the tasks from Workshop 4.
2. This week, I plan to use the knowledge from the workshop in Sprint 4.
3. I don’t have any obstacles for now.

</details>

<details>
<summary>Jesús David Gómez Ávila</summary>

1. I focused on Workshop 4 during the past week.
2. I’m going to implement what I learned in Sprint 4.
3. No blockers to report.


</details>
</details>

<details>
<summary>Weekly 15</summary>
Wednesday 14/05/2025 9:00pm

1. What did you do last week?
2. What will you do this week?
3. Are there any obstacles?

<details>
<summary>Juan Manuel Zapata</summary>

1. I finished Workshop 4, implemented it in our project, and prepared my part of the presentation.
2. I’ll be finishing Sprint 4 this week.
3. We had a lot of issues when applying Workshop 4 to our project — the server kept failing.


</details>

<details>
<summary>Camilo Arbeláez Restrepo</summary>

1. Last week, I completed Workshop 4, integrated it into the project, and got my presentation section ready.
2. This week, I plan to wrap up Sprint 4.
3. We faced several problems while implementing the workshop; the server caused many errors.


</details>

<details>
<summary>Jesús David Gómez Ávila</summary>

1. I wrapped up Workshop 4, applied it to our project, and worked on my part of the presentation.
2. I aim to complete Sprint 4 by the end of this week.
3. We ran into multiple difficulties with the server when trying to use the workshop content in our project.

</details>
</details>

## 6.3 Retrospective
**What should we continue doing (best practices)?**
We should continue distributing tasks as we have been doing, with Camilo as the leader of the programming activities, and Jesús and Juan Manuel in charge of design tasks — this was what worked best for us throughout the project.

**What should we start doing (process improvements)?**
We should start meeting earlier before deadlines to have more time to develop and to work during earlier hours. This was something that affected us throughout the project, and I believe we could have improved the planning for each sprint.

**What should we stop doing (process problems and bottlenecks)?**
We slightly improved the timing for code development, but this time we were delayed with the deliverable, so we need to stop procrastinating in these areas to avoid having to rush everything at the end.