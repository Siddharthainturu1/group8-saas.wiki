

As of now, the system is partially functional but has encountered a few issues during deployment and execution. Here’s a summary of the current status:

1. **Functionality**:
   - The application successfully serves an HTML form where users can upload images.
   - The image upload process works correctly, and the application can send the uploaded image data to the Google Cloud Vision API.
   - The application is capable of receiving label annotations from the Vision API and displaying them as an HTML response.

2. **Current Issues**:
   - **Service Account Key Path Error**: When deployed, the application encounters a `ENOENT` error due to the absolute path of the service account key JSON file. This is because the deployment environment does not recognize the local file path. To resolve this, the key file should be uploaded as part of the deployment and referenced correctly in the code.
   - **Billing Required Error**: The application faced a `PERMISSION_DENIED` error indicating that billing needs to be enabled for the GCP project. Ensure that billing is activated to utilize the Vision API features.
   - **Bucket Access Issues**: During deployment, there was an error indicating that the service account did not have access to the required Google Cloud Storage bucket. This needs to be addressed by granting appropriate permissions to the service account for the bucket.
   - **Output Display**: Currently, the output of detected labels is displayed on a new page. To enhance user experience, the output should be modified to display on the same page after image upload.

3. **Deployment Status**:
   - The application has been deployed to Google App Engine, but due to the issues mentioned above, it is not functioning as expected in the live environment.

