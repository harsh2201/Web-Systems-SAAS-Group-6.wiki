Step 1 : Sign in to Google Cloud Console and create a new project. You will be provided with a unique Project_ID.

![image](https://user-images.githubusercontent.com/89222659/163522972-d745014d-51ee-476c-9f74-3a640c1409b4.png)

Step 2: Activate Google Cloud Shell and validate your credentials with the command -

     **_gcloud auth list_** // shows the active account whose credentials have been obtained.

     **_gcloud config list project_** // shows the Project_ID and active configuration. 


Step 3: Confirming the Java environment for the exercise is the next step.

Step 4: Next, either through the cloud console or via the cloud shell, we must enable the Vision API. Go to API Manager and select "Library" from the Cloud Console. Then look for Vision API and pick it.

![image](https://user-images.githubusercontent.com/89222659/163523079-b685e1e2-a7f6-4e00-9053-3870a7d3458c.png)

Now Enable Vision API.

![image](https://user-images.githubusercontent.com/89222659/163523205-86bbb08a-9002-44d9-b787-67a4f4fa3973.png)

Step 5: At this point, we must allow API queries. In cloud shell, we may utilize gcloud commands. To begin, use - to create an environment variable with your PROJECT ID.

$ export PROJECT_ID=$(gcloud config get-value core/project)

Next, we need to create a new service account to access the Vision API by using:

$ gcloud iam service-accounts create saas-exercise-vision

Next, we construct the private key credentials that will be used by our code to log in as our new service account. Make a JSON file with these credentials and save it. Go to Credentials -> Service Accounts -> Create Service Account to create a service account.

![image](https://user-images.githubusercontent.com/89222659/163523276-d3c6e513-ed26-4ed2-87d5-fbf5b12fb7f5.png)

Step 6: Using the Google App Engine plugin, we created a new project (saas-exercise) in Eclipse.

Step 7: Add Cloud Vision as a project dependency.

Step 8: Using BlobStore, we implemented image upload capability.

Step 9: Used Vision API to analyze the image, retrieve labels, and present them in an HTML view.

Step 10: Replace the service account credentials JSON in the environment variable GOOGLE APPLICATION CREDENTIALS.

Step 11: Run the application on your local machine.

Step 12: Upload the application to GAE.

![image](https://user-images.githubusercontent.com/89222659/163523307-92e6d749-f880-4385-b5dd-d4a2261edb4b.png)