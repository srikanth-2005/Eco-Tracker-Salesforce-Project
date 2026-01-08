# 🌱 Eco Tracker – Salesforce Project

## 📌 Project Overview
**Eco Tracker** is a Salesforce-based **Eco-Friendly Lifestyle Tracking Application** designed to encourage sustainable activities such as **Tree Planting, Recycling, and Energy Saving**.  
Users can log eco-friendly activities through an **Experience Cloud site**, earn points automatically, and track their total contribution toward environmental sustainability.

This project demonstrates **Salesforce core concepts** including:
- Custom Objects & Fields  
- Experience Cloud  
- Profiles & Permissions  
- Record-Triggered Flows  
- Automation & Email Alerts  

---

## 🚀 Features
- 🌍 Community-based Experience Cloud site
- 📝 Log eco-friendly activities with details and images
- ⚡ Automatic point allocation based on activity type
- 📊 Total points calculated and stored on User record
- 📧 Automated email notifications
- 🔐 Role-based access using custom profiles

---

## 🛠️ Technologies Used
- **Salesforce Platform**
- **Experience Cloud**
- **Salesforce Flows (Automation)**
- **Custom Objects & Fields**
- **Reports & Dashboards**

---

## 🧩 Salesforce Components Used

### 🔹 Custom Object
**Eco_Activity__c**

**Fields:**
- `Activity_Name__c` (Text)
- `Type__c` (Picklist: Tree Planting, Recycling, Save Energy)
- `Date__c` (Date)
- `Points__c` (Number)
- `Description__c` (Long Text)
- `Performed_By__c` (Lookup → User)
- `Photo__c` (File Upload)
- `Camera_Access__c` (Checkbox/Text)
- `Location__c` (Geolocation – Latitude & Longitude)

---

### 🔹 Custom User Field
- `Total_Points__c` (Number)

---

### 🔹 Salesforce App
**Eco Tracker App**
- Tabs Included:
  - Eco Activity
  - Reports
  - Dashboards
- Assigned to **Eco_User_Profile**

---

### 🔹 Custom Profile
**Eco_User_Profile**
- Based on: Customer Community User
- Permissions:
  - Read, Create, Edit on Eco_Activity__c
- Tab Visibility:
  - Eco Activity – Default On
- Assigned to Experience Cloud users

---

## ⚙️ Automation (Salesforce Flow)

### 🔄 Record-Triggered Flow on `Eco_Activity__c`
**Trigger:** On Record Create

#### Flow Logic:
1. Check activity `Type__c`
   - Tree Planting → 10 Points
   - Recycling → 7 Points
   - Save Energy → 5 Points
2. Assign points automatically
3. Update Eco Activity record
4. Calculate total points for the user
5. Update `Total_Points__c` on User
6. Send a confirmation email to the user

---

## 🌐 Experience Cloud Setup
- Enabled **Digital Experiences**
- Created site using **Customer Service Template**
- Customized login page using Experience Builder
- Added Eco_User_Profile as site member
- Published the site

---

## ✅ Testing & Validation
- Created new Eco Activity records
- Verified:
  - Points auto-assigned correctly
  - Total user points updated
  - Email notification triggered successfully

---

## 🐞 Troubleshooting Tips
- Use **Flow Debug** for testing
- Check **Flow Interview Logs**
- Ensure **Field-Level Security** is enabled
- Verify profile permissions for community users

---

## 📂 Project Documentation
- Full implementation steps are available in  
  **Eco_Tracker_Full_Implementation_Guide.pdf**

---

## 👤 Author
**Jada Srikanth** & Team  
- LinkedIn: https://www.linkedin.com/in/jada-srikanth-16a234259  
- GitHub: https://github.com/srikanth-2005  

---

## 📜 License
This project is created for **educational and academic purposes**.
