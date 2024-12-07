# Installation
<img width="412" alt="image" src="https://github.com/user-attachments/assets/2edaff4c-8108-4108-a35d-a4a9acd2e128">

1. Clone the repository using HTTPS:
 * Navigate to the CredibleCupid repository at https://github.com/CS-130-Organization/CredibleCupid.git
 * Click the green "Code" button
 * Select the HTTPS tab
 * Click the copy button next to the URL
2. Open the terminal on your computer
3. Navigate to where you want to install the project
```
cd your/preferred/location
```
4. Clone the respository 
```
git clone https://github.com/CS-130-Organization/CredibleCupid.git
```
# Deployment
1. Open the cloned respository
2. Open a terminal window and navigate to ``` CredibleCupid ``` directory
3. Set up environment variables:
 * Create a new file called .env in the root directory
 * Add the following configuration:
```
OPENAI_KEY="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"
```
4. Start the Docker container by running ```make```

The application should now be running locally at ```http://localhost:3000```. 
<img width="388" alt="image" src="https://github.com/user-attachments/assets/317ff45d-a099-40e1-919e-3280f52ee4bd">

Note: Right click and select "Inspect" and select "Toggle device toolbar" to select an iPhone dimension (This is a mobile design running as a web-app).
<img width="591" alt="image" src="https://github.com/user-attachments/assets/b46ee116-8264-4d6f-83f3-9de517c839b8">


