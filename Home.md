# EcoTrack: Environmental Monitoring and Reporting Platform - Django Backend

Django-based web application for managing environmental data, user profiles, alerts, community reporting, sustainability scoring, educational resources, and open data access.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Technologies](#technologies)
- [Installation](#installation)
- [Usage](#usage)
- [API Specifications](#api-specifications)
- [Project Development Process](#project-development-process)
  - [Project Planning and Version Control](#project-planning-and-version-control)
  - [Documentation (Wiki)](#documentation-wiki)
- [Application Description](#application-description)
  - [Main Features](#main-features)
  - [External API Integration](#external-api-integration)
- [Mandatory Features](#mandatory-features)

# Prerequisites

Before running this project, make sure you have the following installed:

- Python
- pip
- Django
- MySQL

## Technologies

<p align="center">
  <img alt="Django" src="https://www.djangoproject.com/m/img/logos/django-logo-negative.png" height="60" />
  <img alt="MySQL" src="https://www.mysql.com/common/logos/mysql-logo.svg" height="60" />
</p>

- [Django](https://www.djangoproject.com/): A high-level Python web framework that encourages rapid development and clean, pragmatic design.
- [MySQL](https://www.mysql.com/): An open-source relational database management system.

# Installation

### Step 1: Clone the repository

Clone the repository to your local machine

<pre><code>git clone https://github.com/your-username/ecotrack-django-backend.git</code></pre>

### Step 2: Install Dependencies
Navigate to the project directory and run

<pre><code>pip install -r requirements.txt</code></pre>

### Step 3: Set Up Database
Make sure you have MySQL installed. Update the database configurations in the settings.py file to match your MySQL setup.

Apply migrations to create database tables:

<pre><code>python manage.py migrate</code></pre>

### Step 4: Start the App
Start the application by running

<pre><code>python manage.py runserver</code></pre>

The app will be running at http://127.0.0.1:8000.

## Usage
Access the application by visiting http://127.0.0.1:8000/api and then the endpoint that you want.
You can use the provided API endpoints to manage environmental data, user profiles, alerts, community reporting, sustainability scoring, educational resources, and open data access.

## API Specifications
You can visit this documentation over here to have a better understanding.
[API Documentation](https://documenter.getpostman.com/view/23159659/2s9YkuaJkD)

NOTE: Keep in mind that requesting any data from the backend requires the user to be logged in and the token to be correctly passed.

NOTE 2: All the endpoints return a status indicating what happened with the request.

## Project Development Process
### Project Planning and Version Control
* Utilize a git repository for version control.
* Embrace a collaborative approach by allowing team members to work independently on their branches and merge code regularly.
* Adopt a branch strategy, such as the [git workflow], and use [pull requests] for code merges to facilitate discussion and review.

# Application Description
## Main Features
### 1. Data Collection:

* Users can submit environmental data from various sources, including IoT sensors, manual observations, or data uploads.
* Data may cover air quality, temperature, humidity, water quality, biodiversity metrics, and more.

### 2. User Profiles:

* Enable users to create and manage profiles, allowing them to track their score and to be able to add their interests.

### 3. Environmental Alerts:

* Implement an alerting system notifying users of significant changes or concerning trends in environmental data.
* Users can configure alert thresholds based on their interests. (Through their user profile)

### 4. Community Reporting:

* Allow users to report environmental issues like pollution, deforestation, or wildlife endangerment.

### 5. Sustainability Score:

* Develop a scoring system assessing users' environmental contributions and sustainability efforts based on provided data and actions taken.
* User gets scores according to his contributions:
   * 5 Points for every Educational Resource he adds.
   * 2 Points for every Report he adds.
   * 1 Point for every environmental data received.

### 6. Educational Resources:

* Provide educational resources, articles, and guides on environmental topics to raise awareness and educate users on sustainable practices.

### 7. Open Data Access:

* Offer APIs for researchers, scientists, and organizations to access aggregated environmental data for research and analysis.

## External API Integration
* Integrate external APIs to enhance functionality and provide additional features.

# Mandatory Features
### 1. CRUD Operations:

* Implement basic CRUD operations on the MySQL database for creating, retrieving, updating, and deleting application data.

### 2. API Documentation:

* Fully document the API using [Postman tool](https://documenter.getpostman.com/view/23159659/2s9YkuaJkD) to enable other developers to understand how to use the API.

This project offers diverse backend API development challenges, allowing customization based on specific needs and interests. It also provides an opportunity to learn how to integrate external APIs effectively.