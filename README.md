# Smart Traffic Management and Route Risk Prediction

This project demonstrates a system for predicting route risk based on real-time traffic data, incident reports, and road conditions. It leverages Supabase for data storage, a `RandomForestClassifier` for machine learning prediction, and FastAPI to expose a real-time risk prediction API. The API is made publicly accessible using ngrok.

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Setup and Installation](#setup-and-installation)
  - [Prerequisites](#prerequisites)
  - [Supabase Configuration](#supabase-configuration)
  - [ngrok Configuration](#ngrok-configuration)
  - [Local Installation](#local-installation)
- [Data Schema](#data-schema)
- [Machine Learning Model](#machine-learning-model)
- [FastAPI Endpoint](#fastapi-endpoint)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

## Project Overview

This system aims to provide real-time route risk assessment for smart traffic management applications. It integrates with Supabase to fetch live data about incidents, road segments, vehicles, and traffic signals. A machine learning model, trained on synthetic data (or real data if available), then predicts a binary risk level ('Safe' or 'Risky') for a given route context. The prediction service is exposed via a FastAPI endpoint, which can be accessed locally or publicly via ngrok.

## Features

-   **Live Data Integration**: Connects to Supabase to fetch real-time traffic and incident data.
-   **Synthetic Data Generation**: Creates synthetic training data for the ML model when live data is unavailable or insufficient.
-   **Machine Learning Model**: Trains a `RandomForestClassifier` to predict route risk.
-   **FastAPI Service**: Exposes a RESTful API for real-time risk predictions.
-   **Public Access with ngrok**: Enables public access to the local FastAPI server for testing and integration.
-   **Modular Notebook Structure**: Organized into sections for clarity and ease of use.

## Setup and Installation

### Prerequisites

Before you begin, ensure you have the following:

-   **Python 3.8+**
-   **Google Colab Environment** (recommended for ease of setup and execution).
-   **Supabase Account and Project**: Obtain your project URL and **Service Role Key**.
-   **ngrok Account and Auth Token**: Sign up for ngrok and get your authentication token.

### Supabase Configuration

1.  **Create a Supabase Project**: If you don't have one, create a new project on the Supabase website.
2.  **Obtain Credentials**: From your Supabase project dashboard, navigate to `Project Settings` > `API`. Copy your `Project URL` and `Service Role Key`.
3.  **Colab Secrets**: Store your Supabase Service Role Key in Colab Secrets (the "🔑" icon in the left panel) with the name `SUPABASE_SERVICE_ROLE_KEY`. *Do not use your `Anon Public Key` for this project as it requires full access to your database for data fetching.*.
4.  **Database Tables**: While the notebook can generate mock data, for real-world usage, populate the following tables in your Supabase project (details in [Data Schema](#data-schema)).

### ngrok Configuration

1.  **Obtain Auth Token**: Sign up for ngrok and copy your `Authtoken` from your ngrok dashboard.
2.  **Colab Secrets**: Store your ngrok Authtoken in Colab Secrets with the name `NGROK_AUTH_TOKEN`.

### Local Installation (if not using Colab)

1.  **Clone the Repository**:
    ```bash
    git clone <repository_url>
    cd <repository_name>
    ```
2.  **Create a Virtual Environment**:
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: `venv\Scripts\activate`
    ```
3.  **Install Dependencies**:
    ```bash
    pip install -r requirements.txt
    ```
    (You can generate `requirements.txt` from the Colab notebook's first cell: `!pip freeze > requirements.txt`)
4.  **Environment Variables**: Set `SUPABASE_SERVICE_ROLE_KEY` and `NGROK_AUTH_TOKEN` as environment variables.

## Data Schema

The project expects the following tables in Supabase for fetching live data. If these tables are empty, the system will use mock data for feature generation.

### `incidents` table
-   `id` (UUID, PK)
-   `description` (TEXT)
-   `location` (GEOMETRY/TEXT)
-   `status` (TEXT, e.g., 'active', 'resolved')
-   `created_at` (TIMESTAMP)
-   `resolved_at` (TIMESTAMP, can be `NULL` if active)

### `road_segments` table
-   `id` (UUID, PK)
-   `name` (TEXT)
-   `start_location` (GEOMETRY/TEXT)
-   `end_location` (GEOMETRY/TEXT)
-   `current_speed` (INT)
-   `congestion` (TEXT, e.g., 'light', 'moderate', 'heavy')
-   `updated_at` (TIMESTAMP)

### `vehicles` table
-   `id` (UUID, PK)
-   `type` (TEXT, e.g., 'car', 'truck', 'ambulance', 'fire', 'police')
-   `location` (GEOMETRY/TEXT)
-   `speed` (INT)
-   `status` (TEXT)

### `traffic_signals` table
-   `id` (UUID, PK)
-   `location` (GEOMETRY/TEXT)
-   `status` (TEXT, e.g., 'green', 'yellow', 'red')
-   `last_changed_at` (TIMESTAMP)

## Machine Learning Model

The system uses a `RandomForestClassifier` to predict route risk. The model is trained on the following features:

-   **`incident_count`**: Number of active incidents.
-   **`avg_speed`**: Average speed across monitored road segments.
-   **`heavy_congestion`**: Count of road segments experiencing heavy congestion.
-   **`signals`**: Total number of traffic signals.
-   **`emergency_density`**: Number of emergency vehicles (`ambulance`, `fire`, `police`).

The target variable `risk` is binary:
-   `risk = 1` (Risky) if `incident_count > 2` OR `heavy_congestion > 3` OR `avg_speed < 25`
-   `risk = 0` (Safe) otherwise.

The model is trained with `stratify=y` to handle potential class imbalance and `class_weight='balanced'` to ensure fair learning across classes.

## FastAPI Endpoint

The FastAPI application exposes a single endpoint:

### `GET /route-risk`

Predicts the current risk level of a route based on live data fetched from Supabase (or mock data if tables are empty).

-   **URL**: `http://<your-ngrok-url>/route-risk`
-   **Method**: `GET`
-   **Response**: `application/json`

#### Example Response (200 OK):

```json
{
  "incident_count": 1,
  "avg_speed": 45,
  "heavy_congestion": 0,
  "signals": 7,
  "emergency_density": 1,
  "route_risk": "Safe"
}
```

Or:

```json
{
  "incident_count": 3,
  "avg_speed": 20,
  "heavy_congestion": 1,
  "signals": 5,
  "emergency_density": 0,
  "route_risk": "Risky"
}
```

## Usage

1.  **Open the Colab Notebook**: Load the `route_risk_prediction.ipynb` notebook in Google Colab.
2.  **Install Libraries**: Run `SECTION 1` to install all necessary Python packages.
3.  **Connect to Supabase**: Run `SECTION 2` to initialize the Supabase client using your `SUPABASE_SERVICE_ROLE_KEY` from Colab Secrets.
4.  **Fetch Live Data**: Run `SECTION 3` to attempt fetching data from your Supabase tables. (Initial run might show "No data found" if tables are empty).
5.  **Generate Synthetic Data**: Run `SECTION 5` to create synthetic data for training the ML model.
6.  **Create Target Label**: Run `SECTION 6` to generate the `risk` target variable.
7.  **Build Dataset**: Run `SECTION 7` to save the generated dataset to `route_risk_dataset.csv`.
8.  **Train ML Model**: Run `SECTION 8` to train the `RandomForestClassifier` and evaluate its performance.
9.  **Save Model**: Run `SECTION 9` to save the trained model as `route_risk_model.pkl`.
10. **Build FastAPI Application**: Run `SECTION 10` to define and start the FastAPI server in a background thread. Look for the `Uvicorn running on http://0.0.0.0:8000` message in the output.
11. **Make API Public with ngrok**: Run `SECTION 12` to authenticate ngrok using your `NGROK_AUTH_TOKEN` from Colab Secrets and establish a public tunnel. It will print your `Public API URL`.
12. **Test the API**: Run `SECTION 13` to send a `GET` request to your public ngrok URL and see the predicted route risk.

## Contributing

Contributions are welcome! Please feel free to open issues or submit pull requests.

## License

This project is licensed under the MIT License.
