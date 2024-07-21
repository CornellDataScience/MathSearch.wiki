![backend-architecture-sp24](https://github.com/user-attachments/assets/ad803414-4d09-422c-945e-022fae1c6627)

## Features
- Serverless Deployment with AWS Lambda
- Continuous, Efficient Deployment with AWS SageMaker: Ensure streamlined, fine-tuned deployments of the YoloV8 model.
- Real-Time Frontend-Backend Communication with WebSockets: Maintain a live, persistent connection to poll for results.
- Concurrent User Request Handling with AWS SQS: Manage and process multiple user requests simultaneously.

## Important Files
- [lambda_function.py](https://github.com/CornellDataScience/MathSearch/blob/main/lambda-container/lambda_function.py): Runs the entire ML pipeline, and communicates with AWS components. Deployed via Docker container to our main AWS Lambda function.