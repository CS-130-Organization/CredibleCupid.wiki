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
1. Open the cloned repository
2. Open a terminal window and navigate to ``` CredibleCupid ``` directory
3. Copy the environment configuration: The project uses environment variables stores in a ```.env``` file. After cloning the repository, copy the same  environment file ```env.Sample``` to ```.env``` in the root of the project
```cp env.Sample .env```
 Open the .env file and configure the following variables:
   ```
   OPENAI_API_KEY=<insert your OpenAI API key>
   ```
You can modify the ```.env``` file as needed to configure any environemnet-specific settings, such as API keys or database configurations.

4. Start the Docker container by running ```make```

The application should now be running locally at ```http://localhost:3000```. 

<img alt="image" src="https://github.com/user-attachments/assets/317ff45d-a099-40e1-919e-3280f52ee4bd" width="292.5" height="633">

Note: Right click and select "Inspect" and select "Toggle device toolbar" to select an iPhone dimension (This is a mobile design running as a web-app).

<img width="591" alt="image" src="https://github.com/user-attachments/assets/b46ee116-8264-4d6f-83f3-9de517c839b8">


