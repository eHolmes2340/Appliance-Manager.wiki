Welcome to the Appliance-Care wiki!

![AppIconSetSite](https://github.com/user-attachments/assets/6ec8ed6c-dc17-4080-b434-caef537f0da8)

1. Overview 

* App Name: Appliance Care
* Description: A mobile app designed to help homeowners manage their appliances. It leverages Google Gemini AI for repair tips and governmental resources to get appliance recalls. 
* Technology Stack: 
   - Frontend: Flutter (Dart) 
   - Backend: Express.js (Node.js) 
   - Database: MySQL (Cloud SQL) 
   - Storage: Firebase Storage (for Images) 
   - Notifications:  Firebase Cloud Messaging, Flutter local notification 
   - Authentication: Firebase Auth

2. Fold Structure 
<img width="229" alt="Screenshot 2025-04-03 at 8 31 20 PM" src="https://github.com/user-attachments/assets/94b4bf24-52d3-46bb-8d7b-1fca46ed414b" />


3. API Intergration 

 
* Frontend 
    - Handles user input and displays data 
    - Firebase Auth: 
      <pre> ```dart Future<bool> sign_in(FirebaseAuth auth, String email, String password) async { // Check if the email and password are empty if (email.isEmpty || password.isEmpty) { return false; } try { // ignore: unnecessary_null_comparison if (await auth.signInWithEmailAndPassword(email: email, password: password) == null) { return false; } else { return true; } } catch (e) { return false; } } ``` </pre>
     - Account Creation 
        <pre> ```dart Future<User> createUser(String email,String password) async
{
 UserCredential userCredential=await FirebaseAuth.instance.createUserWithEmailAndPassword(email: email, password: password);
    User? user= userCredential.user;
  return Future.value(user);
} ``` </pre>

    - Load Dashboard
          <pre> ```dart Future<void> _loadDashboardInfo() async {

    setState(() {
      isLoadingUser = true; // Show loading indicator
    });
    await _loadUserInfo(); // Get user info

    if (userInfo != null) {
      applianceList = await dashboardAppliance(userInfo!.id);
      recallList = await dashboardRecalls();
      await _loadNotifications(); // Load notifications
    }

    //Notification
    //ksetupFirebaseMessaging(); 

    setState(() {}); // Refresh UI after loading
  } ```</pre> 
      
    - Sends HTTP request to the backend 
    - Google Gemini Intergrations 

* Backend 


