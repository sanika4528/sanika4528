# 🔌 API Documentation

## Base URL
```
https://api.travel-reservation.com/v1
```

## Authentication

All requests require JWT token in Authorization header:
```
Authorization: Bearer <token>
```

## Endpoints

### 📍 Routes

#### Search Routes
```
GET /routes/search

Query Parameters:
- origin: string (required)
- destination: string (required)
- date: YYYY-MM-DD (required)
- passengers: number (optional, default: 1)

Response:
[
  {
    "id": "route_123",
    "origin": "Mumbai",
    "destination": "Pune",
    "departure": "2025-06-01T08:00:00Z",
    "arrival": "2025-06-01T11:30:00Z",
    "duration": 210,
    "stops": ["Nashik", "Aurangabad"],
    "totalSeats": 45,
    "availableSeats": 12,
    "price": 450,
    "busType": "AC",
    "amenities": ["WiFi", "USB Charging", "Snacks"],
    "rating": 4.5,
    "operatorId": "operator_456"
  }
]
```

#### Get Route Details
```
GET /routes/:routeId

Response:
{
  "id": "route_123",
  "origin": "Mumbai",
  "destination": "Pune",
  // ... (full route details)
}
```

### 🪑 Seats

#### Get Seat Layout
```
GET /routes/:routeId/seats

Response:
{
  "routeId": "route_123",
  "layout": "2x18",
  "seats": [
    {
      "seatNumber": "A1",
      "row": 1,
      "column": "A",
      "status": "available",
      "price": 450
    },
    {
      "seatNumber": "A2",
      "row": 1,
      "column": "B",
      "status": "booked",
      "price": 450
    }
  ]
}
```

#### Reserve Seat
```
POST /routes/:routeId/seats/:seatNumber/reserve

Body:
{
  "userId": "user_789",
  "duration": 600 // seconds (10 minutes)
}

Response:
{
  "seatNumber": "A1",
  "reservationId": "res_111",
  "expiresAt": "2025-05-31T14:10:00Z",
  "status": "reserved"
}
```

### 📚 Bookings

#### Create Booking
```
POST /bookings

Body:
{
  "routeId": "route_123",
  "seats": ["A1", "A2"],
  "passengers": [
    {
      "name": "John Doe",
      "email": "john@example.com",
      "phone": "+91-XXXXXXXXXX",
      "age": 30,
      "idType": "PAN",
      "idNumber": "XXXXXX"
    }
  ],
  "paymentMethod": "card"
}

Response:
{
  "bookingId": "booking_222",
  "routeId": "route_123",
  "seats": ["A1", "A2"],
  "totalAmount": 900,
  "status": "pending_payment",
  "expiresAt": "2025-05-31T14:30:00Z",
  "ticketUrl": "https://tickets.travel-reservation.com/booking_222"
}
```

#### Get Booking
```
GET /bookings/:bookingId

Response:
{
  "bookingId": "booking_222",
  // ... (booking details)
}
```

#### Cancel Booking
```
DELETE /bookings/:bookingId

Response:
{
  "status": "cancelled",
  "refundAmount": 900,
  "refundStatus": "processed"
}
```

### 💳 Payments

#### Process Payment
```
POST /payments

Body:
{
  "bookingId": "booking_222",
  "amount": 900,
  "currency": "INR",
  "paymentMethod": "card",
  "cardToken": "tok_visa_4242"
}

Response:
{
  "paymentId": "pay_333",
  "status": "success",
  "amount": 900,
  "transactionId": "txn_444"
}
```

### 🗺️ Tracking

#### WebSocket Connection
```
WS /tracking/:bookingId

Messages:
{
  "type": "location_update",
  "latitude": 19.0760,
  "longitude": 72.8777,
  "speed": 65,
  "heading": 180,
  "timestamp": "2025-05-31T14:15:00Z",
  "eta": "2025-05-31T16:45:00Z",
  "distance_remaining": 120
}
```

### 🤖 AI Recommendations

#### Get Route Recommendations
```
GET /ai/recommendations

Query Parameters:
- origin: string (required)
- destination: string (required)
- date: YYYY-MM-DD (required)
- preferences: string (optional) - comfort, budget, time

Response:
[
  {
    "routeId": "route_123",
    "score": 0.95,
    "reason": "Best price-comfort ratio for your preferences",
    "estimatedSavings": 150,
    "popularity": "trending"
  }
]
```

### 📊 Analytics

#### Get User Analytics
```
GET /analytics/user

Response:
{
  "totalBookings": 25,
  "totalSpent": 12500,
  "averageSpent": 500,
  "favoriteRoutes": ["Mumbai-Pune", "Pune-Bangalore"],
  "recentBookings": []
}
```

#### Get Operator Analytics
```
GET /analytics/operator

Response:
{
  "totalBookings": 5000,
  "revenue": 2250000,
  "occupancyRate": 0.78,
  "averageRating": 4.3,
  "topRoutes": [],
  "dailyMetrics": []
}
```

## Error Responses

### 400 Bad Request
```json
{
  "error": "INVALID_REQUEST",
  "message": "Origin is required",
  "code": 400
}
```

### 401 Unauthorized
```json
{
  "error": "UNAUTHORIZED",
  "message": "Invalid or expired token",
  "code": 401
}
```

### 404 Not Found
```json
{
  "error": "NOT_FOUND",
  "message": "Route not found",
  "code": 404
}
```

### 500 Server Error
```json
{
  "error": "INTERNAL_ERROR",
  "message": "An unexpected error occurred",
  "code": 500
}
```
