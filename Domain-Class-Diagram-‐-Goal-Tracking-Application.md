# Domain Class Diagram - Goal Tracking Application

This page presents the domain class diagram for the application, visualized with the domain class diagram. The diagram illustrates the key entities, their attributes, and their relationships within the application's domain.

---

![image](https://github.com/user-attachments/assets/b818d00c-81f9-4971-b4d9-955dc3eeef12)

---

## Class Descriptions

**User**
* Represents a user of the application.
* **Attributes:**
    * `Username` (string): Username of the user.

**Goal**
* Represents a user's goal.
* **Attributes:**
    * `Title` (string): Title of the goal.
    * `Progress` (float): Current progress of the goal.
    * `Status` (string): Current status of the goal.

**Task**
* Represents a task associated with a goal.
* **Attributes:**
    * `Title` (string): Title of the task.
    * `Progress` (float): Current progress of the task.
    * `Status` (string): Current status of the task.

**Points**
* Represents the points earned by a user for completing tasks.
* **Attributes:**
    * `Amount` (int): Number of points earned.
    * `Description` (string): Description of the points earned.

**Reward**
* Represents a reward that can be redeemed with points.
* **Attributes:**
    * `Title` (string): Title of the reward.
    * `Description` (string): Description of the reward.

