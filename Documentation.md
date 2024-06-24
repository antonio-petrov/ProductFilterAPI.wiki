# Product Filter API

This API provides functionality to filter and highlight products based on various criteria.

## Table of Contents

- [Endpoints](#endpoints)
- [Models](#models)
- [Filtering](#filtering)
- [Highlighting](#highlighting)
- [Response](#response)
- [Error Handling](#error-handling)
- [Setup and Installation](#setup-and-installation)
- [Running Tests](#running-tests)

## Endpoints

### GET /filter

```
GET /filter?minprice=5&maxprice=20&size=medium&highlight=green,blue
```

## Models

### Product

```json
{
  "title": "string",
  "price": 0,
  "sizes": ["string"],
  "description": "string"
}
```

### FilterResult

```json
{
  "products": [Product],
  "filter": {
    "minPrice": 0,
    "maxPrice": 0,
    "sizes": ["string"],
    "commonWords": ["string"]
  }
}
```

## Filtering

Products can be filtered based on:
- Price range (minimum and maximum)
- Size

If no filters are applied, all products are returned.

## Highlighting

Words specified in the `highlight` parameter will be wrapped with `<em>` tags in the product descriptions.

Example:

```
"This trouser perfectly pairs with a <em>green</em> shirt."
```

## Response

The API returns a JSON object containing:
- Filtered list of products
- Filter object with:
  - Minimum and maximum prices of all products
  - List of all available sizes
  - List of 10 most common words in product descriptions (excluding the top 5 most common)

## Error Handling

If an error occurs during processing, the API will return a 500 Internal Server Error with a generic error message.

## Setup and Installation

1. Clone the repository
2. Navigate to the project directory
3. Run `dotnet restore` to install dependencies
4. Run `dotnet build` to build the project
5. Run `dotnet run` to start the API

## Running Tests

To run the unit tests:

1. Navigate to the test project directory
2. Run `dotnet test`
```
