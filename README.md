# Inventory Management System

## Description

This is a Python-based application developed to simplify inventory management. It provides a RESTful API built with Flask and a command-line interface (CLI) for managing inventory records.

The application integrates with the OpenFoodFacts API to retrieve additional product information using barcodes or product names.

## Features

- Add new inventory items.
- Retrieve all inventory records.
- Retrieve details of a specific product.
- Update product prices and stock quantities.
- Delete inventory items.
- Search for products using barcodes or product names.
- Fetch additional product information from the OpenFoodFacts API.
- Interact with the system through a command-line interface (CLI).

## API Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Home page |
| GET | `/inventory` | Retrieve all inventory items |
| GET | `/inventory/<id>` | Retrieve a specific inventory item |
| POST | `/inventory` | Add a new inventory item |
| PATCH | `/inventory/<id>` | Update an inventory item |
| DELETE | `/inventory/<id>` | Delete an inventory item |
| GET | `/products/search` | Search for products using OpenFoodFacts |

## Installation and Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd inventory-management
```

### 3. Create a Virtual Environment

```bash
python3 -m venv venv
```

### 4. Activate the Virtual Environment

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Running the Application

#### Start the Flask API

```bash
python3 app.py
```

#### Run the CLI

```bash
python3 cli.py
```

## Future Improvements

1. Develop a graphical user interface (GUI).
2. Implement user authentication and authorization.
3. Introduce persistent database storage.

## Author

Naima Mohammed.
