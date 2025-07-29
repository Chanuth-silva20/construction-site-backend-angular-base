# Construction Site Backend with Angular Base

## Overview

The Construction Site Backend with Angular Base project is a comprehensive backend solution for managing construction site activities. Built with Node.js, TypeScript, and Express.js, this system provides robust APIs for construction management applications including site management, order processing, supplier management, and employee administration.

## Features

- **🏗️ Site Management**: Organize and categorize construction sites efficiently
- **👥 Employee Management**: Comprehensive staff management with role-based access control
- **📦 Inventory Management**: Track construction materials and supplies seamlessly
- **🛒 Order Management**: Complete order processing workflow with approval systems
- **🚚 Delivery Management**: Efficiently handle and track deliveries for better logistics
- **🏪 Supplier Management**: Maintain comprehensive supplier database and relationships
- **💰 Payment Management**: Handle payment processing and tracking
- **🔐 Authentication & Authorization**: JWT-based secure authentication system
- **📋 Category Management**: Organize items and resources by categories
- **⚙️ Permission Rules**: Flexible permission system with customizable rules
- **📊 Approval Workflows**: Multi-level approval processes for orders and requests

## Technologies Used

- **Backend Framework**: Node.js with Express.js
- **Language**: TypeScript
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT (JSON Web Tokens)
- **Password Hashing**: bcrypt
- **File Upload**: Multer
- **Email**: Nodemailer with email templates
- **Logging**: Winston
- **Environment**: dotenv
- **CORS**: Cross-Origin Resource Sharing support

## Project Structure

```
src/
├── config/           # Configuration files
├── controllers/      # Request handlers and business logic
├── dao/             # Data Access Objects
├── enums/           # TypeScript enums for constants
├── interfaces/      # TypeScript interfaces
├── loaders/         # Application loaders (Express, MongoDB, Logger)
├── middleware/      # Custom middleware (Multer, etc.)
├── models/          # MongoDB/Mongoose models
├── routes/          # API route definitions
├── services/        # Business logic services
└── util/           # Utility functions
```

## API Endpoints

### Authentication
- `POST /api/auth/login` - User authentication

### Employee Management
- `GET /api/employees` - Get all employees
- `POST /api/employees` - Create new employee
- `GET /api/employees/:id` - Get employee by ID
- `PUT /api/employees/:id` - Update employee
- `PUT /api/employees/status` - Update employee status
- `GET /api/employees/type/:type` - Get employees by type
- `GET /api/employees/image/:name` - Get employee avatar

### Categories
- `GET /api/categories` - Get all categories
- `POST /api/categories` - Create new category
- `GET /api/categories/:id` - Get category by ID
- `PUT /api/categories/:id` - Update category
- `DELETE /api/categories/:id` - Delete category

### Items
- `GET /api/items` - Get all items
- `POST /api/items` - Create new item
- `GET /api/items/:id` - Get item by ID
- `GET /api/items/supplier/:supplierId` - Get items by supplier
- `PUT /api/items/:id` - Update item
- `DELETE /api/items/:id` - Delete item

### Orders
- `GET /api/orders` - Get all orders
- `POST /api/orders` - Create new order
- `GET /api/orders/:id` - Get order by ID
- `PUT /api/orders/:id` - Update order
- `PUT /api/orders/status` - Update order status
- `POST /api/orders/comments` - Add comments to order

### Suppliers
- `GET /api/suppliers` - Get all suppliers
- `POST /api/suppliers` - Create new supplier
- `GET /api/suppliers/:id` - Get supplier by ID
- `PUT /api/suppliers/:id` - Update supplier
- `DELETE /api/suppliers/:id` - Delete supplier

### Sites
- `GET /api/sites` - Get all sites
- `POST /api/sites` - Create new site
- `GET /api/sites/:id` - Get site by ID
- `PUT /api/sites/:id` - Update site
- `DELETE /api/sites/:id` - Delete site

### Deliveries
- `GET /api/deliveries` - Get all deliveries
- `POST /api/deliveries` - Create new delivery
- `GET /api/deliveries/:id` - Get delivery by ID
- `PUT /api/deliveries/:id` - Update delivery
- `DELETE /api/deliveries/:id` - Delete delivery

### Payments
- `GET /api/payments` - Get all payments
- `POST /api/payments` - Create new payment
- `GET /api/payments/:id` - Get payment by ID
- `PUT /api/payments/:id` - Update payment
- `DELETE /api/payments/:id` - Delete payment

### Permissions
- `GET /api/permissions` - Get all permissions
- `POST /api/permissions` - Create new permission
- `GET /api/permissions/:id` - Get permission by ID
- `PUT /api/permissions/:id` - Update permission
- `DELETE /api/permissions/:id` - Delete permission

### Rules
- `GET /api/rules` - Get all rules
- `POST /api/rules` - Create new rule
- `GET /api/rules/:id` - Get rule by ID
- `PUT /api/rules/:id` - Update rule
- `DELETE /api/rules/:id` - Delete rule

### Approvals
- `GET /api/approvals` - Get all approvals
- `POST /api/approvals` - Create new approval
- `GET /api/approvals/:id` - Get approval by ID
- `PUT /api/approvals/:id` - Update approval
- `DELETE /api/approvals/:id` - Delete approval

## Employee Types

The system supports three types of employees:
- **procurement_staff**: Handle purchasing and supplier relationships
- **staff_supervisor**: Oversee staff operations and workflows
- **site_manager**: Manage construction sites and overall operations

## Order Status Flow

Orders follow a comprehensive status workflow:
- `Pending` → `Waiting for Approval` → `Approved`/`Declined`
- `Approved` → `Placed` → `Partially Delivered` → `Delivered`
- Special statuses: `Partially Approved`, `Referred`, `Returned to Originator`

## Permission System

The application includes a flexible permission system with the following permissions:
- **Manager Users** (1): Manage user accounts and roles
- **Create Orders** (2): Create new purchase orders
- **Approve Orders** (3): Approve pending orders
- **View Orders** (4): View order information
- **Manage Items** (5): CRUD operations on inventory items
- **Manage Deliveries** (6): Handle delivery operations
- **Manage Categories** (7): Organize item categories
- **Manage Suppliers** (8): Supplier relationship management
- **Manage Sites** (9): Construction site management
- **Manage Rules** (10): Configure business rules
- **Manage Permissions** (11): Permission system administration

## Data Models

### Employee
```typescript
interface IEmployee {
    empId: number;
    firstName: string;
    lastName: string;
    department: string;
    email: string;
    phone: string;
    status: string;
    type: string;
    permissions: [];
    avatar: string;
}
```

### Order
```typescript
interface IOrder {
    orderReferenceNo: number;
    orderNotes: string;
    site: string;
    supplier: string;
    deliveryAddress: string;
    expectedDeliveryDate: Date;
    total: number;
    items: [];
    status: string;
    approvals: [];
    comments: [];
    createdBy: string;
}
```

### Item
```typescript
interface IItem {
    itemName: string;
    itemCode: string;
    defaultUnit: string;
    supplier: [];
    categories: [];
}
```

## Setup Instructions

### Prerequisites

Ensure you have the following installed on your local machine:
- **Node.js** (v14.x or higher)
- **MongoDB** (v4.0 or higher)
- **npm** or **yarn** package manager

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Chanuth-silva10/construction-site-backend-angular-base.git
   cd construction-site-backend-angular-base
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Environment Configuration**:
   Create a `.env` file in the root directory and add the following variables:
   ```env
   PORT=3005
   MONGODB_URI=mongodb://localhost:27017/construction_site_db
   SECRET=your_jwt_secret_key
   NODE_ENV=development
   ```

4. **MongoDB Setup**:
   - Start your MongoDB service
   - The application will automatically connect to the database specified in MONGODB_URI

5. **Build the application**:
   ```bash
   npm run build-ts
   ```

## Running the Application

### Development Mode
```bash
npm run start:watch
```
This will start the server with nodemon for automatic restarts on file changes.

### Production Mode
```bash
npm start
```

### Build Only
```bash
npm run build
```

The server will start on the port specified in your `.env` file (default: 3005).

## API Testing

Once the server is running, you can test the API endpoints using tools like:
- **Postman**
- **Insomnia**
- **cURL**

Example authentication request:
```bash
curl -X POST http://localhost:3005/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "password": "password"}'
```

## File Upload

The application supports file uploads for employee avatars. Files are stored in the `public/employee/` directory and can be accessed via:
```
GET /public/employee/filename.ext
```

## Logging

The application uses Winston for logging. Logs are written to:
- Console (development)
- `./logs/logs.log` file

Log levels: error, warn, info, debug, silly

## Error Handling

The application includes comprehensive error handling:
- All controllers include try-catch blocks
- Errors are logged using Winston
- Standardized error responses are sent to clients
- HTTP status codes are properly utilized

## Security Features

- **JWT Authentication**: Secure token-based authentication
- **Password Hashing**: bcrypt for secure password storage
- **CORS**: Cross-origin request handling
- **Input Validation**: Request body validation
- **File Upload Security**: Controlled file upload with Multer

## Development Guidelines

### Code Structure
- Follow TypeScript conventions
- Use interfaces for type definitions
- Implement proper error handling
- Include logging for debugging
- Follow RESTful API principles

### Adding New Features
1. Create interface in `src/interfaces/`
2. Create model in `src/models/`
3. Create DAO in `src/dao/`
4. Create service in `src/services/`
5. Create controller in `src/controllers/`
6. Add routes in `src/routes/routes.ts`

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the ISC License.

## Author

**Chanuth Maduka**

---

For any questions or support, please contact the development team.
