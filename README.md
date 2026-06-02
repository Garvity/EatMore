# EatMore

EatMore is a food-ordering and restaurant-management monorepo. The backend is a Spring Boot API backed by MongoDB with JWT authentication and Cloudinary image uploads. The frontend is a React + Vite single-page app that uses Redux Persist for session state, client-side search, and protected customer/admin flows.

## Features

- User registration and login
- Restaurant browsing and menu viewing
- Client-side restaurant search
- Cart management and checkout
- Order history and profile editing
- Admin restaurant, menu item, and order management
- MongoDB persistence for users, carts, orders, restaurants, and items
- JWT-based backend protection for authenticated routes

## Tech Stack

### Backend

- Java 17
- Spring Boot 3.5.6
- Spring Web
- Spring Security
- Spring Data MongoDB
- JWT (`jjwt`)
- Cloudinary
- Lombok

### Frontend

- React 19
- Vite 7
- React Router DOM 7
- Redux Toolkit
- Redux Persist
- Tailwind CSS 4
- MUI / Emotion
- Sonner
- React Icons

## Repository Layout

```text
Backend/
  src/main/java/com/example/EatMore/
    config/
    controllers/
    dto/
    entity/
    filters/
    repositories/
    services/
    utility/
  src/main/resources/application.yml
Frontend/
  src/
    components/
    hooks/
    redux/
    Routes/
```

## Prerequisites

- Java 17
- Maven wrapper support (`./mvnw`)
- Node.js with npm
- MongoDB connection string
- Cloudinary account credentials

## Environment Variables

### Backend

The backend reads configuration from environment variables and also imports an optional `.env` file from the repo root via `file:../.env`.

```env
DB_URL=mongodb://localhost:27017/your-database
CLOUDINARY_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
JWT_SECRET=your_jwt_secret
```

The Mongo database name is `FoodStore`.

### Frontend

Create a frontend `.env` file with the API base URL for your backend.

```env
VITE_API_BASE_URL=http://localhost:8080
```

## Run Locally

### 1) Start the backend

```bash
cd Backend
./mvnw spring-boot:run
```

The backend runs on port `8080` by default.

### 2) Start the frontend

```bash
cd Frontend
npm install
npm run dev
```

The frontend runs on port `5173` by default.

### 3) Open the app

- Frontend: `http://localhost:5173`
- Backend: `http://localhost:8080`

## Common Scripts

### Backend

```bash
cd Backend
./mvnw test
./mvnw clean package
```

### Frontend

```bash
cd Frontend
npm run build
npm run preview
npm run lint
```

## API Overview

All protected routes require a Bearer JWT unless noted otherwise.

### Auth / User

- `POST /user/addUser` - register a new user (public)
- `POST /user/login` - authenticate and receive a JWT (public)
- `PUT /user/updateUser/{userId}` - update a user profile

### Cart

- `POST /cart/addCartItem/{uId}` - add an item to a user's cart
- `GET /cart/getCartItem/{uId}` - fetch a user's cart
- `DELETE /cart/removeCartItem/{uId}/{iId}` - decrement a cart item
- `DELETE /cart/removeWholeCartItem/{uId}/{iId}` - remove an item completely from the cart
- `DELETE /cart/removeCart/{uId}` - clear the full cart

### Orders

- `POST /order/addOrder` - place an order
- `GET /order/allOrders` - list all orders
- `GET /order/{userId}` - list orders for one user
- `PUT /order/updateStatus/{orderId}?status=...` - update order status
- `DELETE /order/delete/{orderId}` - delete an order

### Admin / Restaurants

- `GET /admin/allrestraunt` - list restaurants (public)
- `GET /admin/allItems/{rId}` - list menu items for a restaurant
- `POST /admin/addrestraunt` - add a restaurant
- `POST /admin/addItem/{itemId}` - add a menu item
- `DELETE /admin/removeRest/{rId}` - remove a restaurant
- `DELETE /admin/removeitem/{rId}/{iId}` - remove a menu item

## Frontend Routes

- `/` - home / restaurant listing
- `/user/login` - sign in
- `/user/register` - sign up
- `/user/profile` - profile page
- `/user/cart` - cart page
- `/user/cheackout` - checkout page
- `/user/orderhistory` - order history
- `/user/restaraunt/:restId` - restaurant menu page
- `/user/search` - search results
- `/admin/restaraunts` - admin restaurant manager
- `/admin/menu/:rId` - admin menu item manager
- `/admin/orders` - admin orders page

## Deployment Notes

- The backend Dockerfile expects the build context to be the repo root because it copies the `Backend/` folder into the image.
- Example Docker build from the repo root:

```bash
docker build -f Backend/Dockerfile -t eatmore-backend .
```

- If you deploy the frontend to Vercel or another SPA host, keep the React Router rewrite rule in `Frontend/vercel.json`.
- The backend CORS configuration currently allows `http://localhost:5173` and `https://eat-more-zeta.vercel.app`. Update it if you host the frontend somewhere else.

## Notes

- The codebase intentionally uses the spellings `restraunt` and `restaraunt` in routes, filenames, and API calls. Use those exact strings when wiring requests.
- Admin access is currently gated in the frontend by the email `neeraj@gmail.com`; there is no separate backend admin role model.
- Restaurant and menu images are uploaded through Cloudinary from base64 data URLs.
