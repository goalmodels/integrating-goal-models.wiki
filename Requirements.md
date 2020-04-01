## Requirements
### 1. Functional Requirements
#### 1.1 User Requirements
* **1.1.1** Users shall be able to visualize any type of goal models with their input data.
* **1.1.2** Users shall be able to add sub goals or sub tasks to the existing model.
* **1.1.3** Users shall be able to delete sub goals or sub tasks from the existing model.
* **1.1.4** Users shall be able to modify the existing model in terms of object, role and relationship name.
* **1.1.5** Users shall be able to access to their goal models which are created and modified before.
* **1.1.6** Users shall be able to export their visualized models in PNG format.

#### 1.2 System Requirements
##### 1.2.1 Goal Models
*  **1.2.1.1** The system should support the three strategies of goal models.
*  **1.2.1.2** The system should accept JSON data as input.
*  **1.2.1.2** The system should export goal model in JSON, PNG and JPEG format.

##### 1.2.2 Editing and Modifiying
*  **1.2.2.1** The system should give the authorization to users adding sub goals or sub tasks to the existing model.
*  **1.2.2.2** The system should give the authorization to users deleting sub goals or sub tasks from the existing model.
*  **1.2.2.3** The system should give the authorization to users modifying the existing model in terms of object, role and relationship name.

### 2. Nonfunctional Requirements

#### 2.1. Security
*  **2.1.1** The personal information, contact information, copyrighted contents, license issues and everything related to these paradigms should be respected and considered.
*  **2.1.2** System shall be protected against SQL injection.
*  **2.1.3** Storing of passwords should conform to security standards such as hashing.

#### 2.2. Reliability
*  **2.2.1** The system shall serve to 3000 users without breaking.

#### 2.3. Availability
*  **2.3.1**  Project shall be available on Web platforms.

#### 2.4. Performance
*  **2.4.1** The system shall respond to 100 requests per second.
*  **2.4.2** Maximum response time shall be at most 500 ms.