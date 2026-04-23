# Product Inventory API

A high-performance RESTful API designed for managing product inventories. This repository showcases clean API design, robust data transformation, and strict validation patterns essential for production-grade backends.

## Features
- **RESTful Resource Routes**: Clean and predictable endpoint structure.
- **API Resources**: Specialized transformation layer for JSON consistency.
- **Mass Assignment Protection**: Secured model attributes for data safety.
- **Advanced Validation**: Dynamic slug generation and server-side rules.
- **Pagination**: Optimized for high-volume datasets.

## Architecture & Engineering Signals

### 🏗 Architecture Notes
- **API Resource Layer**: Uses `ProductResource` to decouple database structure from the API response. This allows the database schema to change without breaking client-side integrations.
- **Model Slugging**: Logic for generating SEO-friendly slugs is handled in the `FormRequest` layer, ensuring clean data before it reaches the controller.

### 🧠 Design Decisions
1. **REST Standards**: Implemented consistent HTTP status codes (201 for Created, 204 for Deleted) to follow industry best practices for API communication.
2. **Resource Paginations**: Enabled pagination by default to prevent memory exhaustion on large datasets, a critical consideration for e-commerce performance.
3. **Soft Deletes (Planned)**: The structure is ready for Soft Deleting to ensure data recovery, reflecting a focus on enterprise data safety.

## Example API Request
### Create Product
`POST /api/products`
```json
{
    "name": "Mechanical Keyboard",
    "price": 89.99,
    "stock": 50,
    "category": "Electronics"
}
```

## Setup Instructions
1. `composer install`
2. `php artisan migrate`
3. `php artisan serve`
