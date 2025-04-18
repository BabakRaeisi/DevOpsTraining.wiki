 

## Project Goal
 [Project Repo is here](https://github.com/BabakRaeisi/ServerlessRecipeApp.git)
.The goal of this project is to build a serverless, scalable, and cost-efficient web application that allows users to share and browse cooking recipes. The application is structured around two main user roles:

- **Admin**: Has access to an authentication-protected panel where they can create new recipes, delete existing ones, and manage the content.
- **User**: Can visit the public site, browse recipes, and like them to indicate preference.

All backend operations such as saving, retrieving, updating likes, and deleting recipes are handled by AWS Lambda functions behind an API Gateway. Recipes are stored in a DynamoDB table with fields for title, ingredients, steps, and a like count.

Authentication is implemented using Amazon Cognito. Admin users receive a temporary password via email, log in through the frontend interface, and must reset their password and verify their email before gaining access to admin functionality.

The frontend is built with React and hosted on a private S3 bucket, served securely via Amazon CloudFront. This allows the application to be delivered quickly and securely over HTTPS without managing any servers.

By leveraging serverless AWS components, the architecture supports automatic scaling and minimizes operational overhead, following a pay-as-you-go model.

Build a fully serverless web application for sharing recipes that supports two user roles:

- **Admin**: can log in, create, delete, and manage recipes.
- **User**: can browse public recipes and like them.

The goal is to use only serverless AWS services to reduce infrastructure maintenance, allow auto-scaling, and minimize costs through a pay-per-use model.

---

## AWS Services Used

- **S3**: static hosting for frontend
- **CloudFront**: CDN + HTTPS for serving frontend
- **DynamoDB**: NoSQL database to store recipes
- **API Gateway (HTTP API)**: REST API endpoints
- **Lambda**: backend logic for all routes
- **Cognito**: authentication for admin access
- **IAM**: roles and permissions for Lambda
- **CloudFormation**: infrastructure as code for provisioning everything

---

## Project Structure

```
ServerlessRecipeApp/
└── code/
    ├── frontend/
    │   ├── src/
    │   ├── public/
    │   ├── dist/
    │   └── configs/
    └── platform/
        └── serverless-infra.yaml
```

---

## CloudFormation Template Overview

This CloudFormation template is responsible for provisioning and connecting all serverless components needed for the recipe sharing application. It handles:

- **Frontend Delivery**: 
  - Creates an S3 bucket to host the frontend files privately.
  - Sets up a CloudFront distribution with HTTPS, pointing to the S3 bucket as origin.

- **Data Layer**:
  - Provisions a DynamoDB table called `recipes` to store all recipe data with attributes for id, title, ingredients, steps, and likes.

- **Authentication**:
  - Creates a Cognito User Pool to manage authentication.
  - Defines a User Pool Client for the frontend to interact with the pool.
  - Creates a predefined admin user and sends a temporary password via email.

- **API and Compute Layer**:
  - Deploys an HTTP-based API Gateway.
  - Configures a JWT authorizer using Cognito for protected routes.
  - Creates six AWS Lambda functions, each responsible for handling a specific API route: health check, auth token test, list recipes, create recipe, delete recipe, and like a recipe.
  - Each Lambda function is granted permissions only to the operations it needs via dedicated IAM roles (read, write, update, delete).

- **Routing and Integration**:
  - Adds individual routes in API Gateway for each endpoint.
  - Binds each route to its respective Lambda function via proxy integrations.

---

### Template:
```
platform/serverless-infra.yaml
```

### Provisions:

- S3 Bucket (private) for static frontend
- CloudFront distribution (HTTPS, with OAI)
- DynamoDB table: `recipes`
- Cognito User Pool, Client, and Admin User (email invite)
- API Gateway HTTP API with JWT authorizer
- 6 Lambda functions:
    - `GET /recipes`
    - `POST /recipes`
    - `DELETE /recipes/{id}`
    - `PUT /recipes/like/{id}`
    - `GET /auth`
    - `GET /health`
- IAM Roles + Permissions per Lambda function
- Lambda inline code defined in the YAML

---

## Deployment Instructions

### Step 1 – Deploy CloudFormation Stack

Upload `serverless-infra.yaml` to CloudFormation.

Required parameters:

```
APIName:         e.g. RecipeServerlessAPI
UserPoolName:    e.g. RecipeUserPool
Username:        e.g. admin
UserEmail:       your@email.com
```

Wait for `CREATE_COMPLETE`.

---

### Step 2 – Configure Frontend

Copy these values from the CloudFormation Outputs tab:

```ts
// src/configs/aws-exports.ts
export const AWS_PROJECT_REGION = "<CognitoRegion>"
export const AWS_COGNITO_REGION = "<CognitoRegion>"
export const AWS_USER_POOLS_ID = "<UserPoolId>"
export const AWS_USER_POOLS_WEB_CLIENT_ID = "<UserPoolClientId>"
```

```ts
// src/configs/config.tsx
export const CONFIG_API_URL = "<HttpApiEndpoint>"
```

---

### Step 3 – Build Frontend

```bash
cd frontend
npm install
npm run build
```

Output appears in `dist/`

---

### Step 4 – Upload to S3

Upload the contents of the `dist/` folder to the S3 bucket provisioned (starts with `frontend-chapter-4-`).

Files to upload:

```
index.html
assets/
```

---

### Step 5 – Open the Application

Access your app via the CloudFront URL:

```
https://your-cloudfront-domain.cloudfront.net
```

Go to `/admin`, login using credentials sent via email (temporary password).
Change password, verify email, and proceed.

---

## API Routes

| Method | Path                      | Description                    |
|--------|---------------------------|--------------------------------|
| GET    | `/recipes`               | List all recipes               |
| POST   | `/recipes`               | Create a new recipe (auth)     |
| DELETE | `/recipes/{id}`          | Delete a recipe (auth)         |
| PUT    | `/recipes/like/{id}`     | Increment recipe like count    |
| GET    | `/auth`                  | JWT test endpoint              |
| GET    | `/health`                | Health check                   |

---

## Outputs

```
HttpApiEndpoint             → Main API URL
UserPoolId                  → Cognito User Pool ID
UserPoolClientId            → Cognito App Client ID
CognitoRegion               → AWS region of user pool
CloudFrontDistributionUrl  → Public HTTPS frontend URL
```

---

## Notes

- All backend logic is implemented as inline Python Lambda functions
- DynamoDB table name is hardcoded: `recipes`
- Lambda roles follow least-privilege principle (read/write/update/delete per use case)
- JWT authorization is enforced via API Gateway + Cognito
- CloudFront uses OAI and custom error mapping for S3
- No public access to S3 bucket; access is via CloudFront only

---

For custom domain & SSL setup, refer to [this Link](https://github.com/BabakRaeisi/DevOpsTraining/wiki/Custom-domain-set-up-for-AWS-website)
