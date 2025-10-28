# 🧾 Streamlining Ticket Assignment for Efficient Support Operations

## 📘 Overview  
This project focuses on developing an **automated ticket assignment system** to streamline support operations.  
The system ensures that incoming tickets are automatically assigned to the correct user group or platform, thereby reducing delays, improving operational efficiency, and enhancing customer satisfaction.

---

## 🚀 Objectives  
- Automate ticket routing and minimize manual effort.  
- Assign tickets accurately to relevant support groups.  
- Improve response and resolution times.  
- Enhance transparency and optimize resource utilization.

---

## 🏗️ Tech Stack  
- **Platform:** ServiceNow (or applicable ticketing system)  
- **Technologies:** JavaScript, GlideRecord, Flow Designer, ACLs  
- **Modules Used:** Users, Roles, Groups, Tables, Access Control Lists (ACLs), Flow  

---

## 📋 Project Structure & Steps  

### 1️⃣ Create Users  
Define individual support users responsible for resolving tickets.  

🖼️ **Demo Screenshot:**  
![Create Users Step](assets/create_user.png)

---

### 2️⃣ Create Groups  
Create user groups such as *Certificate Group* and *Platform Group* to categorize tickets.  

🖼️ **Demo Screenshot:**  
![Create Groups Step](assets/create_groups.png)

---

### 3️⃣ Create Roles  
Define roles that determine access permissions and assign them to users.  

🖼️ **Demo Screenshot:**  
![Create Roles Step](assets/create_roles.png)

---

### 4️⃣ Create Table  
Build a custom table to store and manage ticket data, including ticket details and group mapping.  

🖼️ **Demo Screenshot:**  
![Create Table and Columns](assets/create_table.png)

### 4️⃣.1 Create Columns
Add necessary columns to the table to store relevant ticket information.

🖼️ **Demo Screenshot:**
![Create Columns Step](assets/create_colums.png)

---

### 5️⃣ Assign Roles & Users to Groups  
Link users and roles to specific groups (Certificate or Platform) for proper permission handling.  

🖼️ **Demo Screenshot:**  
![Assign Roles & Users Step](assets/assign_roles_to_groups.png)

---

### 6️⃣ Assign Role to Table  
Ensure only authorized roles have access to the ticket table using ACLs and table permissions.  

🖼️ **Demo Screenshot:**  
![Assign Role to Table Step](assets/assign_roles to_table.png)

---

### 7️⃣ Create ACL (Access Control List)  
Implement ACLs to control data visibility and modification rights based on user roles.  

🖼️ **Demo Screenshot:**  
![Create ACL Step](assets/created_ACL.png)

### 7️⃣.1 Additional ACLs
Set up additional access control lists as needed for comprehensive security.

🖼️ **Demo Screenshot:**
![Other ACLs](assets/other_ACLs.png)

---

### 8️⃣ Create Flow  
Use **Flow Designer** to automate the process of assigning tickets:  
- Assign operation tickets to the appropriate *Group* or *Platform Group*.  

🖼️ **Demo Screenshot:**  
![Flow Step](assets/create_flow.png)

---

## ✅ Conclusion  
This automated system effectively reduces human dependency in ticket management.  
It ensures:  
- Timely ticket assignment  
- Improved accuracy  
- Increased team efficiency  
- Enhanced end-user satisfaction  

---
