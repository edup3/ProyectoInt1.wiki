## 1. Introduction

### 1.1 Purpose 
The purpose of this project is to create software for buisiness that will help people who are sick and seeking information about their symptoms. The software aims to help people find specialized medical assistance for their specific diagnosis, avoiding inaccurate online information. 

### 1.2 Scope
The primary software product is bAImax, a web application that will use a chatbot for ill people to input their symptoms. Using AI and thoroughly asking questions, the software should be able to give the user a diagnosis and redirect them to a medical professional specialized in what they may have.

Overall, bAImax is centered around increasing the accuracy of initial health assessments, providing personalized guidance, and connecting users with specialized medical care, improving healthcare experiences for sick people. All this while taking care of user's privacy, protecting their data, and building trust in the platform.

### 1.3 Product Overview
* #### 1.3.1 Product Perspective
Our product is related to a larger healthcare ecosystem.

**Healthcare ecosystems —-> bAImax web application —-> External interfaces**

First, there are healthcare ecosystems are a network of interconnected entities, organizations, and individuals, for example, hospitals and clinics. Then there is bAImax, which serves as an interface for users searching for health assessment, and finally, external interfaces, which refer to the connections and interactions with bAImax, for instance, public health databases.

* #### 1.3.2 Product Functions
bAImax will do accurate health assessments, provide educational content to users about their health condition, facilitate connections with specialized medical assistance, and help with scheduling medical appointments.

* #### 1.3.3 User characteristics
Our product is intended for all kinds of users. The only thing they must know to use our product is how to use a computer, read, and write. The product will be used by people with limited or no medical knowledge and may have ongoing health conditions. If the user has problems with technology, it can be used by family members or friends to assist the use of the system. Finally, the user has to have access to an internet connection and a translator if their first language isn't the one of the application.

* #### 1.3.4 Limitations

### 1.4 Definitions

## 2. References

* **Sample Input/Output Formats or Results of User Surveys:**

The SRS could include examples of symptom inputs and health assessment outputs to help illustrate the expected data formats and system responses. The system may also present findings from user surveys done during the system's development phases. This information will tell us about user preferences, expectations, and satisfaction levels.

* **Supporting or Background Information:**

Background information could cover the current state of healthcare technology and trends in AI-assisted diagnostics. It provides context for the development of bAImax.

* **Description of the Problems to be Solved by the Software:**

The SRS should outline the problems or challenges that bAImax aims to address, such as providing accurate health assessments, guiding users toward appropriate actions, connecting users with specialized medical assistance, and offering to schedule medical appointments.

Sample input/output formats, user survey results, and descriptions of the problems to be solved by the software are to be considered to be a part of the requirements. Supporting or background information is not considered part of the strict functional requirements for the bAImax software system.

## 3. Specific Requirements

### 3.1 External Interfaces
**Inputs:**

* **User Symptom Input:** The purpose is to allow users to input their symptoms for health assessments, they will do this through the web application interface which will answer them in real-time.
* **User Authentication:** The purpose is to secure user accounts and ensure privacy, users will enter usernames and passwords during the login process.

**Outputs:**

* **Health Assessment Results:** The purpose is to give users potential diagnoses, medical centers where they could be treated, and if they want, the system could schedule medical appointments. This will be displayed on the web application interface after the user enters their symptoms.

### 3.2 Functions
* **FR01:** The system must identify potential conditions or diagnosis based on the input provided by the user.
* **FR02**: The system must provide the user with contact information on where to find the recommended medical care.
* **FR03**: The system must provide real-time feedback to users during the interaction.
* **FR04:** The system must use AI algorithms to understand and analyze the user's symptoms.
* **FR05**: Users should be able review historical health assessments and recommendations.
* **FR06:** The system should incorporate accessibility features so that users with disabilities can use it.
* **FR07:** The system must provide contextual guidance to users during the symptom input process, ensuring clarity and understanding.
* **FR08:** The system should help users schedule appointments with doctors based on their diagnosis.
* **FR09:** The system should provide users with personalized health education content based on their diagnosis, promoting good decision-making.
* **FR10:** The system must integrate with emergency response services, allowing users to quickly access emergency assistance when needed.
* **FR11:** The system should include a user-friendly feedback mechanism, allowing users to provide comments on the accuracy of health assessments.
* **FR12:** The system must provide a user registration process for new users and authentication for existing users.
* **FR12:** The system must have an user friendly UI for interacting with the ChatBot


### 3.3 Usability Requirements
* **UR01:** The admin should be able to inspect the conversations between the chatbot and the users.  
* **UR02:** The user interface should be intuitive, user-friendly, and accessible to individuals.    
* **UR03:** The system should allow the user to chat with a real doctor instead of the chatbot.
* **UR04:** The system should provide the user with the option for a real doctor to check the conversation with the chatbot.

### 3.4 Performance Requirements
* **PR01:** The system should be able to be used by multiple users simultaneously.
* **PR02:** The system should be available for users at all times.
* **PR03:** The system should respond to user inputs within a reasonable time frame, ensuring a smooth and efficient user experience.

### 3.5 Logical Database Requirements
* **LDR01:** The admin must be able to manage the database of medical centers.
* **LDR02:** The admin should be able to handle the scheduling of medical appointments.    

### 3.6 Design Constraints
**Data security:** The system must have strict data security so that the privacy and confidentiality of the user can be protected. This constraint imposes strict boundaries on the system design to prioritize data security. 

## 4. Video

[bAImax Video](https://youtu.be/BQa1gVWKS5w?feature=shared)

## 5. Project Management

[Backlog](https://github.com/users/edup3/projects/3/views/1)