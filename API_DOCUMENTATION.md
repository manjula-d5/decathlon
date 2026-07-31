# TryOn API Documentation

## Overview
This API service manages virtual try-on functionality for a retail fashion application. It enables customers to explore fitting room inventory, view similar products, manage color variants, and provide feedback on items. The service integrates RFID reader technology to track items in fitting rooms and manage customer interactions.

---

## API Endpoints

### 1. **Get Today's Try-On Items**
**Endpoint:** `GET /api/tryons/todays-try-on-items`

**Purpose:** Retrieves a list of all items available for try-on today from the inventory.

**Use Case:**
- Display available items in the try-on section
- Show trending or featured items for the current day
- Initialize the home screen with latest available products

**Response Type:** `TryOnApiResponse`

**Parameters:** None

**Response Example:**
```json
{
  "items": [
    {
      "id": "item_123",
      "name": "Summer Dress",
      "brand": "FashionBrand",
      "sku": "SKU_001",
      "category": "Dresses",
      "price": 99.99,
      "image_url": "https://..."
    }
  ]
}
```

---

### 2. **Get Fitting Room Locations**
**Endpoint:** `GET /api/tryons/fitting-room-locations`

**Purpose:** Retrieves all available fitting room locations in the store.

**Use Case:**
- Map fitting room locations for staff assistance
- Enable location-based notifications
- Track customer movement within fitting rooms
- Direct customers to available fitting rooms

**Response Type:** `FittingRoomResponse`

**Parameters:** None

**Response Example:**
```json
{
  "locations": [
    {
      "id": "room_001",
      "name": "Fitting Room A",
      "section": "Floor 1",
      "is_available": true,
      "capacity": 2,
      "rfid_reader_id": "READER_A1"
    }
  ]
}
```

---

### 3. **Get Recent Fitting Room Entries (5 Minutes)**
**Endpoint:** `GET /api/tryons/recent-fitting-room-entries-in-5min`

**Purpose:** Retrieves all RFID-detected entries into fitting rooms from the last 5 minutes.

**Use Case:**
- Monitor real-time activity in fitting rooms
- Identify which items are being tried on
- Track fitting room occupancy in real-time
- Provide staff with live fitting room status
- Enable analytics on item popularity

**Response Type:** `TryOnApiResponse`

**Parameters:** None

**Response Example:**
```json
{
  "entries": [
    {
      "timestamp": "2026-07-23T10:15:30Z",
      "fitting_room_id": "room_001",
      "item_id": "item_123",
      "rfid_tag_id": "RFID_ABC123",
      "entry_type": "ENTER"
    }
  ]
}
```

---

### 4. **Get Color Variants**
**Endpoint:** `GET /api/tryons/color-variants`

**Purpose:** Retrieves available color variations for a specific product.

**Use Case:**
- Display all color options for an item in the try-on preview
- Allow customers to virtually try items in different colors
- Check color availability in inventory
- Enable color comparison features

**Parameters:**
- `sku` (String, Required): Stock Keeping Unit of the product

**Response Type:** `Response<ResponseBody>`

**Response Example:**
```json
{
  "colors": [
    {
      "color_name": "Red",
      "color_code": "#FF0000",
      "image_url": "https://...",
      "in_stock": true,
      "quantity": 5
    },
    {
      "color_name": "Blue",
      "color_code": "#0000FF",
      "image_url": "https://...",
      "in_stock": true,
      "quantity": 3
    }
  ]
}
```

---

### 5. **Call Staff Assistance**
**Endpoint:** `GET /api/tryons/staff-assistance-call`

**Purpose:** Sends a request for staff assistance from a specific fitting room location.

**Use Case:**
- Customer requests help from fitting room
- Alert staff members to assist a customer
- Request size adjustments or alternative items
- Queue management for customer service

**Parameters:**
- `tryOnLocation` (String, Required): The fitting room or location ID requesting assistance

**Response Type:** `Response<ResponseBody>`

**Response Example:**
```json
{
  "status": "success",
  "ticket_id": "ASSIST_001",
  "estimated_wait_time_seconds": 120,
  "message": "Staff assistance has been requested"
}
```

---

### 6. **Get Similar Products**
**Endpoint:** `GET /api/products/similar-products`

**Purpose:** Retrieves products similar to the one being tried on based on brand and gender category.

**Use Case:**
- Recommend alternative items while customer is in fitting room
- Cross-sell similar products
- Suggest complementary items (e.g., accessories)
- Increase average order value through recommendations
- Help customers discover matching items

**Parameters:**
- `brand` (String, Required): Brand name of the reference product
- `gender` (String, Required): Gender category (e.g., "Women", "Men", "Unisex")

**Response Type:** `SimilarProductsResponse`

**Response Example:**
```json
{
  "similar_items": [
    {
      "id": "item_456",
      "name": "Similar Dress",
      "brand": "FashionBrand",
      "sku": "SKU_002",
      "price": 89.99,
      "similarity_score": 0.95,
      "image_url": "https://..."
    }
  ]
}
```

---

### 7. **Create Checkout Entry**
**Endpoint:** `POST /api/checkout-info/entries`

**Purpose:** Creates a checkout entry when a customer decides to purchase items.

**Use Case:**
- Initiate transaction for items tried on
- Record purchase decision
- Link customer to cart items
- Generate sales records
- Enable payment processing

**Request Type:** `CheckoutRequest`

**Response Type:** `CheckoutResponse`

**Request Example:**
```json
{
  "customer_id": "CUST_001",
  "fitting_room_id": "room_001",
  "items": [
    {
      "sku": "SKU_001",
      "quantity": 1,
      "color": "Red",
      "size": "M",
      "price": 99.99
    }
  ],
  "total_amount": 99.99
}
```

**Response Example:**
```json
{
  "checkout_id": "CHK_001",
  "status": "created",
  "customer_id": "CUST_001",
  "total_amount": 99.99,
  "next_step": "payment"
}
```

---

### 8. **Submit Item Rating**
**Endpoint:** `POST /api/tryons/item-rating`

**Purpose:** Submits customer feedback and ratings for items tried on.

**Use Case:**
- Collect customer satisfaction feedback
- Build product ratings and reviews
- Identify popular items
- Feed machine learning recommendations
- Improve product selection strategy
- Track fitting room experience quality

**Request Type:** `ItemRatingRequest`

**Response Type:** `ItemRatingResponse`

**Request Example:**
```json
{
  "item_id": "item_123",
  "sku": "SKU_001",
  "customer_id": "CUST_001",
  "fitting_room_id": "room_001",
  "rating": 4,
  "fit_rating": "GOOD",
  "comfort_rating": "EXCELLENT",
  "quality_rating": "GOOD",
  "comments": "Great fit, very comfortable",
  "would_recommend": true
}
```

**Response Example:**
```json
{
  "rating_id": "RATE_001",
  "status": "recorded",
  "message": "Thank you for your feedback!"
}
```

---

## Architecture & Integration

### RFID Integration
- Real-time fitting room monitoring via RFID readers
- Automatic item tracking when placed in fitting rooms
- Live inventory updates based on item movement

### Workflow
1. Customer enters fitting room
2. RFID reader detects item entry
3. System retrieves today's available items
4. Customer can view color variants and similar products
5. If assistance needed, customer calls staff via `staff-assistance-call`
6. Upon decision, customer creates checkout entry
7. After try-on, customer submits rating
8. System updates analytics and recommendations

---

## Why These Endpoints Are Needed

| Endpoint | Business Value | Technical Purpose |
|----------|---|---|
| **Today's Items** | Drive engagement with daily inventory | Initialize UI with relevant products |
| **Fitting Rooms** | Manage store operations | Support location-based features |
| **Recent Entries** | Real-time analytics & staffing | RFID-based inventory tracking |
| **Color Variants** | Enhanced product discovery | Support virtual try-on features |
| **Staff Assistance** | Customer service excellence | Queue and workflow management |
| **Similar Products** | Cross-sell & upsell | Increase transaction value |
| **Checkout Entry** | Sales transaction capture | Payment & order processing |
| **Item Rating** | Customer insights & feedback | Product improvement & ML training |

---

## Error Handling
All endpoints should handle:
- 400: Invalid parameters
- 401: Unauthorized access
- 404: Resource not found
- 500: Server errors
- Network timeouts and retries

---

## Performance Considerations
- Cache today's items for 1 hour
- Cache fitting room locations for 30 minutes
- Real-time queries for recent entries (no caching)
- Rate limit color variants to 10 requests per minute per SKU
- Use pagination for large product lists

