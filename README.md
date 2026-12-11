# Package Tracking System – OpenShift Deployment

## 1. Project Overview

This project is a Package Tracking System deployed on Red Hat OpenShift.

The application consists of:
- **Frontend:** User interface for interacting with the application.
- **User Service:** Handles user registration and login.
- **Order Service:** Handles package and order operations.
- **Database:** PostgreSQL database for storing application data.

The application is deployed using OpenShift resources such as Deployments, Services, Routes, ConfigMaps, Secrets, and Persistent Volume Claims.

## 2. Technologies and Tools

- Red Hat OpenShift
- Kubernetes
- OpenShift CLI (`oc`)
- Podman
- Docker / Containerfiles
- Node.js
- PostgreSQL
- YAML
- Git and GitHub
- Tekton Pipelines

## 3. Project Structure

```text
openshift-phase3/
│
├── backend/
│   ├── userservice/
│   └── orderservice/
│
├── frontend/
│
└── openshift/
    ├── database.yaml
    ├── usersvc.yaml
    ├── ordersvc.yaml
    ├── frontend.yaml
    ├── routes.yaml
    ├── s2i.yaml
    ├── pipeline.yaml
    └── pipelinerun.yaml
```

## 4. OpenShift Deployment

### Prerequisites

- An OpenShift cluster and an active account.
- OpenShift CLI (`oc`) installed.
- Access to the project namespace.

### Step 1: Login to OpenShift

```bash
oc login <OPENSHIFT_API_URL>
```

### Step 2: Select the project

```bash
oc project haninnyassinn23-dev
```

### Step 3: Deploy the application resources

Navigate to the `openshift` directory and apply the YAML files:

```bash
oc apply -f database.yaml
oc apply -f usersvc.yaml
oc apply -f ordersvc.yaml
oc apply -f frontend.yaml
oc apply -f routes.yaml
```

These files create the required OpenShift resources for the application.

### Step 4: Verify the deployment

Check the application pods:

```bash
oc get pods
```

Check the Deployments and Services:

```bash
oc get deployments
oc get services
```

Check the Routes:

```bash
oc get routes
```

## 5. Accessing the Application

The frontend is publicly accessible through the following OpenShift Route:

**Frontend URL:**

https://frontend-haninnyassinn23-dev.apps.rm2.thpm.p1.openshiftapps.com

Backend Routes:

- User Service: https://user-route-haninnyassinn23-dev.apps.rm2.thpm.p1.openshiftapps.com
- Order Service: https://order-route-haninnyassinn23-dev.apps.rm2.thpm.p1.openshiftapps.com

## 6. Source-to-Image (S2I) – Bonus

OpenShift Source-to-Image (S2I) is used to build the backend service images directly from source code.

The project uses the Node.js 20 UBI9 builder image.

### Step 1: Create the BuildConfigs

```bash
oc apply -f s2i.yaml
```

### Step 2: Start the builds manually

```bash
oc start-build userbuild
oc start-build orderbuild
```

### Step 3: Check build status

```bash
oc get builds
oc get imagestreams
```

The generated images are stored in OpenShift ImageStreams and used by the backend Deployments.

## 7. OpenShift Pipeline – Bonus

A Tekton Pipeline automates the S2I build process for both backend services.

The Pipeline consists of:

- **Task:** `start-s2i-build` – starts an OpenShift BuildConfig.
- **Pipeline:** `backend-s2i-pipeline` – runs the backend builds sequentially.
- **PipelineRun:** Executes the Pipeline.

### Step 1: Create the Task and Pipeline

```bash
oc apply -f pipeline.yaml
```

### Step 2: Run the Pipeline

```bash
oc create -f pipelinerun.yaml
```

### Step 3: Monitor the execution

```bash
oc get pipelineruns
oc get taskruns
```

The Pipeline first builds the User Service and then builds the Order Service.

A successful PipelineRun has the status `Succeeded`.

## 8. Useful OpenShift Commands

```bash
oc get all
oc get pods
oc get deployments
oc get services
oc get routes
oc get builds
oc get pipelines.tekton.dev
oc get taskruns
oc get pipelineruns
```

## 9. Repository

GitHub Repository:

https://github.com/nouransherif0/openshift-phase3
