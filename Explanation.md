Step 1 : Sign in to Google Cloud Console and create a new project. You will be provided with a unique Project_ID.
https://github.com/rinypanoop/saas-exercise/blob/main/screenshots/saas_2.png

Step 2: Activate Google Cloud Shell and validate your credentials with the command -

     **_gcloud auth list_** // shows the active account whose credentials have been obtained.

     **_gcloud config list project_** // shows the Project_ID and active configuration. 


Step 3: Confirming the Java environment for the exercise is the next step.

Step 4: Next, either through the cloud console or via the cloud shell, we must enable the Vision API. Go to API Manager and select "Library" from the Cloud Console. Then look for Vision API and pick it.

https://github.com/rinypanoop/saas-exercise/blob/main/screenshots/saas_3.png

Now Enable Vision API.

https://github.com/rinypanoop/saas-exercise/blob/main/screenshots/saas_4.png

Step 5: At this point, we must allow API queries. In cloud shell, we may utilize gcloud commands. To begin, use - to create an environment variable with your PROJECT ID.

$ export PROJECT_ID=$(gcloud config get-value core/project)

Next, we need to create a new service account to access the Vision API by using:

$ gcloud iam service-accounts create saas-exercise-vision

Next, we construct the private key credentials that will be used by our code to log in as our new service account. Make a JSON file with these credentials and save it. Go to Credentials -> Service Accounts -> Create Service Account to create a service account.

https://github.com/rinypanoop/saas-exercise/blob/main/screenshots/saas_5.png

Step 6: Using the Google App Engine plugin, we created a new project (saas-exercise) in Eclipse.

Step 7: Add Cloud Vision as a project dependency.

Step 8: Using BlobStore, we implemented image upload capability.

Step 9: Used Vision API to analyze the image, retrieve labels, and present them in an HTML view.

Step 10: Replace the service account credentials JSON in the environment variable GOOGLE APPLICATION CREDENTIALS.

Step 11: Run the application on your local machine.

Step 12: Upload the application to GAE.

https://github.com/rinypanoop/saas-exercise/blob/main/screenshots/saas_10.png