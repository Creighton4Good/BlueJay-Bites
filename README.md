# BlueJay-Bites

### Providing food, saving valuable resources, and benefitting the environment & community.

## Overview 
Our app helps students find free food on the Creighton University campus while reducing food waste and addressing food insecurity. When events have extra food, organizers can post it in the app, and students receive real-time notifications with location and timing details. It’s a simple, scalable solution that makes better use of resources already on campus while ensuring surplus food reaches those who can use it.

---

## Features:
* Organizers can create/manage events, which includes key event info (title, food type/dietary restrictions, servings, building, images, etc)
* Event page shows lists of events with info for the user to evaluate
* Notifications notify user when an event becomes available
* Map helps user navigate to their destination
* Admins can manage the events and roles, and monitor the app

---

## For a quick demo of the app's structure:
Take a look [here](https://creighton4good.github.io/BlueJay-Bites/prototype.html)

---

## Tech Stack:

**Frontend**
* React Native with Expo, targeting iOS, Android, and web
* TypeScript
* Expo Router for navigation

**Backend**
* Spring Boot 3.5.7 (Java 21)
* MySQL 9.x for persistence
* Spring Data JPA / Hibernate for ORM
* Spring Security for role-based authorization
* Maven for dependency management

**Authentication**
* Microsoft Entra ID single sign-on, so users log in with their Creighton accounts

**Infrastructure**
* AWS ECS Fargate for the backend, RDS for the database, S3 for photos, and an application load balancer

---

## Running the app locally:
Follow the steps below to run the app either on Expo Go or on the web.

### Prerequisites
* Expo Go app (iOS or Android)
* npm or yarn
* Node.js
* Maven
* MySQL Server
* Java JDK 21

---

## Step 1: Setup
Clone the repository:
```
git clone https://github.com/Creighton4Good/BlueJay-Bites.git
cd bluejay-bites
```

---

## Step 2: Start the backend

In a terminal (i.e. windows powershell or command prompt), run:

```
cd backend
```
Then:

```
mvn spring-boot:run
```
After running, can view backend endpoints at `localhost:8080`

### Troubleshooting Maven Challenges with VSCode

**1. Ensure that Java Developer Kit (JDK) is installed on your device.**

* To do this, run `java --version`

**2. Ensure that Maven is installed on your device.**

* To do this, run `mvn -v`

**3. Ensure that the "Extension Pack for Java" is installed within your VisualStudio Code application.**

* To do this, click the Extensions icon and search for "Extension Pack for Java."
   * If not installed, click the "Install" button.
   * If installed, do not take any action.

### Manual Installation of Maven

<details>
<summary><b>Click to expand Section</b></summary>
  
---

#### Step 1: Download Software 

**1. Navigate to the Apache Maven [website](https://maven.apache.org/download.cgi) to download the software.**

**2. Under the "Binary Zip Archive" section, find the "Link" sub-section.** 

* Click to download the "apache-maven-x.xx.x-bin.zip" file, in which the "x" acts as a placeholder for the most current version of Maven.

**3. Extract the ZIP file and move the file to your preferred location on your device.**

---

#### Step 2: Set Environment Variables for Maven on Mac

**1. Open a window in your Terminal.**

**2. Determine shell file type.**
* To do this, run `echo $0`
  * If your shell file is a `~/.zshrc`, run `nano ~/.zshrc`
  * If your shell file is a `~/.bash_profile`, run `nano ~/.bash_profile`

**3. Write the following lines in your shell file to set the environment variable for Maven.**

* NOTE: replace 'your-path-to-maven' with the path to the location where you saved your Maven download.
* To find and copy this path location, right click the folder, press and hold the option key, then click "Copy Folder Name as Pathname."

```
export M2_HOME=/your-path-to-maven
export PATH=$PATH:$M2_HOME/bin
```
**4. Save changes on the shell.**

* Press `Ctrl + 0`
* Then press `Enter`
* Then, if prompted, press `Y`
* Then, if necessary, press `Enter` again.
* Lastly, press `Ctrl + X`

**5. Reload changes on Terminal.**
* Run `source ~/.zshrc` or `source ~/.bash_profile`

**6. Ensure that Maven was properly installed.**

* Run `mvn -v`
* If no errors arise, then it has been correctly installed!

---

#### Step 3: Set Environment Variables for Maven on Windows

</details>

---

## Step 3: Start the frontend
**1. Open a second terminal**

**2. Install Frontend Dependencies**
   
```
npm install
```
### For mobile version of application:
* Ensure phone is on same wifi as computer

The app works out the backend address automatically. On a physical device it uses the LAN address of the Expo dev server, and on simulators it falls back to the usual loopback addresses, so you normally do not need to configure anything.

If you do need to point the app at a specific backend, find your IP address from a terminal:
* Mac: `ipconfig getifaddr en0`
* Windows: `ipconfig` -> look for IPv4 address
* Linux: `hostname -I`

Then set EXPO_PUBLIC_API_URL in a .env file:
```
EXPO_PUBLIC_API_URL=http://YOUR_IP_ADDRESS:8080
```

Note that this only applies to native. On web the app always uses http://localhost:8080 and ignores this variable. Remember to remove a stale value if you set one, since pointing at the wrong host causes confusing authentication errors.

**3. Run the frontend (for mobile or web)**

```
npx expo start
``` 
or 
```
npm start
```

**4. Accessing the app**
* Open `localhost:8081` on browser for web
* Scan the QR code to access Expo Go on mobile

---

## Creighton4Good BlueJay Bites Development Team (past and present)
_Erika Germinario_
* A Creighton University alum, class of 2026, with a double major in Psychology and Computer Science. On BlueJay Bites, she worked across frontend development, authentication, and user roles, with a focus on making the app practical and easy to use.

_Jerome Bustarga_
* A Creighton University alum, class of 2026. He loves building web applications, and working on something that creates real impact is close to his heart. On BlueJay Bites he focused on backend development and building out the app's cloud infrastructure.

_Torin O'Connor_
* A Creighton University student of the class of 2028, with a major in Data Science. In his free time, he enjoys playing sports, his trombone, and traveling the world. He saw the opportunity this project provided to help the environment and local communities and was excited to make a positive impact.

_Catherine Larson_
* Catherine is a Creighton University student graduating in 2027. She is double-majoring in Data Science and Computer Science, and minoring in Musical Theatre and Mathematics. She is a member of Creighton's College of Arts & Sciences Honors Program. Catherine is enthusiastic about sharing her project management, quality assurance, and programming skills to assist the community! Through Bluejay Bites, Catherine is excited to contribute to establishing consistent documentation to maintain Bluejay Bites' open-source compatibility.

_Timmy Brienza_
* Timmy is a student at Creighton University studying Business Intelligence and Analytics along with Computer Science. Outside of Creighton for Good, he serves as his fraternity's VP of Administration, works as a campus tour guide, and enjoys participating in intramural sports with his friends. Timmy joined Creighton for Good to learn more about software development and grow in his computer science abilities.

_Iñigo Peleteiro Zorrilla_
* Iñigo is a Creighton international student comming from university of Deusto, in Bilbao, Spain . He studies Software engineering and he is used to work as System administrator and DevOps, he is part of the 0xdecode CS team and is an active volunteer as reinforcement teacher at itaka eskolapios.

_Yewon Yu_
* Yewon is a student at Ewha Womans University in South Korea majoring in cybersecurity. She studied at Creighton University as an exchange student in the Fall 2026 semester. Yewon joined Creighton for Good to apply what she learned in class to a real project and to learn more about how a software project works end to end, from cybersecurity to CI/CD.


## Contributions

For details on contributing to the application, take a look [here](https://github.com/Creighton4Good/BlueJay-Bites?tab=contributing-ov-file)

## Questions?

Feel free to email creighton4good@gmail.com

## License:
This project is licensed uner the MIT license - take a look at the [license](https://github.com/Creighton4Good/BlueJay-Bites?tab=License-1-ov-file) for details
