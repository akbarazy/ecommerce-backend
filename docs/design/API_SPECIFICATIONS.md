# API SPECIFICATIONS

### Register
### `POST /api/auth/register`
- **Access:** Public
- **Request:**
  ```json
  {
    "name": "string",
    "email": "string",
    "password": "string"
  }
  ```
- **Response - 201 Created:**
  ```json
  {
    "success": true,
    "message": "Register successful",
    "data": {
      "id": 1,
      "name": "string",
      "email": "string",
      "phone": null,
      "address": null,
      "role": "CUSTOMER"
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 400 Bad Request:**
  ```json
  {
    "success": false,
    "message": "Validation failed",
    "data": {
      "field": "error message"
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 409 Conflict:**
  ```json
  {
    "success": false,
    "message": "Email is already exists",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Login
### `POST /api/auth/login`
- **Access:** Public
- **Request:**
  ```json
  {
    "email": "string",
    "password": "string"
  }
  ```
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Login successful",
    "data": {
      "token": "string",
      "tokenType": "Bearer",
      "user": {
        "id": 1,
        "name": "string",
        "email": "string",
        "phone": "string",
        "address": "string",
        "role": "CUSTOMER"
      }
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 400 Bad Request:**
  ```json
  {
    "success": false,
    "message": "Validation failed",
    "data": {
      "field": "error message"
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 401 Unauthorized:**
  ```json
  {
    "success": false,
    "message": "Invalid email or password",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Logout
### `POST /api/auth/logout`
- **Access:** User & Admin (Authenticated)
- **Request:**
  Header: `Authorization: Bearer <token>`
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Logout successful",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika belum login.

---

### Get Profile
### `GET /api/users/me`
- **Access:** User & Admin (Authenticated)
- **Request:**
  Header: `Authorization: Bearer <token>`
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Profile fetched successfully",
    "data": {
      "id": 1,
      "name": "string",
      "email": "string",
      "phone": "string",
      "address": "string",
      "role": "CUSTOMER"
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika belum login.
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "User not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Update Profile
### `PUT /api/users/me`
- **Access:** User & Admin (Authenticated)
- **Request:**
  Header: `Authorization: Bearer <token>`
  ```json
  {
    "name": "string",
    "phone": "string",
    "address": "string"
  }
  ```
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Profile updated successfully",
    "data": {
      "id": 1,
      "name": "string",
      "email": "string",
      "phone": "string",
      "address": "string",
      "role": "CUSTOMER"
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 400 Bad Request:**
  ```json
  {
    "success": false,
    "message": "Validation failed",
    "data": {
      "field": "error message"
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika belum login.
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "User not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Change Password
### `PUT /api/users/me/password`
- **Access:** User & Admin (Authenticated)
- **Request:**
  Header: `Authorization: Bearer <token>`
  ```json
  {
    "currentPassword": "string",
    "newPassword": "string"
  }
  ```
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Profile changed successfully",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 400 Bad Request:**
  ```json
  {
    "success": false,
    "message": "Current password is incorrect",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika belum login.
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "User not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Get All Products
### `GET /api/products`
- **Access:** Public
- **Request:**
  Query: `search`, `categoryId`, `minPrice`, `maxPrice`, `page`, `size`, `sort`
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Products fetched successfully",
    "data": {
      "content": [
        {
          "id": 1,
          "name": "string",
          "description": "string",
          "categoryId": 1,
          "categoryName": "string",
          "options": [
            {
              "id": 1,
              "productId": 1,
              "name": "Size",
              "values": ["40", "41"],
              "createdAt": "2026-11-29T19:00:00",
              "updatedAt": "2026-11-29T19:00:00"
            }
          ],
          "variants": [
            {
              "id": 1,
              "productId": 1,
              "productName": "string",
              "sku": "SKU-001",
              "price": 500000.00,
              "stock": 10,
              "weight": 500.00,
              "imageUrl": "string",
              "optionValues": [
                {
                  "id": 1,
                  "optionId": 1,
                  "optionName": "Size",
                  "value": "40"
                }
              ],
              "createdAt": "2026-11-29T19:00:00",
              "updatedAt": "2026-11-29T19:00:00"
            }
          ],
          "createdAt": "2026-11-29T19:00:00",
          "updatedAt": "2026-11-29T19:00:00"
        }
      ],
      "pageable": {},
      "totalElements": 1,
      "totalPages": 1
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Get Product Detail
### `GET /api/products/{id}`
- **Access:** Public
- **Request:**
  Path: `id`
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Product fetched successfully",
    "data": {
      "id": 1,
      "name": "string",
      "description": "string",
      "categoryId": 1,
      "categoryName": "string",
      "options": [
        {
          "id": 1,
          "productId": 1,
          "name": "Size",
          "values": ["40"],
          "createdAt": "2026-11-29T19:00:00",
          "updatedAt": "2026-11-29T19:00:00"
        }
      ],
      "variants": [
        {
          "id": 1,
          "productId": 1,
          "productName": "string",
          "sku": "SKU-001",
          "price": 500000.00,
          "stock": 10,
          "weight": 500.00,
          "imageUrl": "string",
          "optionValues": [
            {
              "id": 1,
              "optionId": 1,
              "optionName": "Size",
              "value": "40"
            }
          ],
          "createdAt": "2026-11-29T19:00:00",
          "updatedAt": "2026-11-29T19:00:00"
        }
      ],
      "createdAt": "2026-11-29T19:00:00",
      "updatedAt": "2026-11-29T19:00:00"
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "Product not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Get Product Variants
### `GET /api/products/{id}/variants`
- **Access:** Public
- **Request:**
  Path: `id`
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Product variants fetched successfully",
    "data": [
      {
        "id": 1,
        "productId": 1,
        "productName": "string",
        "sku": "SKU-001",
        "price": 500000.00,
        "stock": 10,
        "weight": 500.00,
        "imageUrl": "string",
        "optionValues": [
          {
            "id": 1,
            "optionId": 1,
            "optionName": "Size",
            "value": "40"
          }
        ],
        "createdAt": "2026-11-29T19:00:00",
        "updatedAt": "2026-11-29T19:00:00"
      }
    ],
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "Product not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Get Variant Detail
### `GET /api/products/variants/{variantId}`
- **Access:** Public
- **Request:**
  Path: `variantId`
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Product variant fetched successfully",
    "data": {
      "id": 1,
      "productId": 1,
      "productName": "string",
      "sku": "SKU-001",
      "price": 500000.00,
      "stock": 10,
      "weight": 500.00,
      "imageUrl": "string",
      "optionValues": [
        {
          "id": 1,
          "optionId": 1,
          "optionName": "Size",
          "value": "40"
        }
      ],
      "createdAt": "2026-11-29T19:00:00",
      "updatedAt": "2026-11-29T19:00:00"
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "ProductVariant not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Create Product
### `POST /api/admin/products`
- **Access:** Admin (`ROLE_ADMIN`)
- **Request:**
  Header: `Authorization: Bearer <token>`
  ```json
  {
    "name": "string",
    "description": "string",
    "categoryId": 1,
    "options": [
      {
        "name": "Size",
        "values": ["40", "41"]
      }
    ],
    "variants": [
      {
        "sku": "SKU-001",
        "price": 500000.00,
        "stock": 10,
        "weight": 500.00,
        "imageUrl": "string",
        "variantOptions": [
          {
            "optionName": "Size",
            "value": "40"
          }
        ]
      }
    ]
  }
  ```
- **Response - 201 Created:**
  ```json
  {
    "success": true,
    "message": "Product created successfully",
    "data": {
      "id": 1,
      "name": "string",
      "description": "string",
      "categoryId": 1,
      "categoryName": "string",
      "options": [
        {
          "id": 1,
          "productId": 1,
          "name": "Size",
          "values": ["40"],
          "createdAt": "2026-11-29T19:00:00",
          "updatedAt": "2026-11-29T19:00:00"
        }
      ],
      "variants": [
        {
          "id": 1,
          "productId": 1,
          "productName": "string",
          "sku": "SKU-001",
          "price": 500000.00,
          "stock": 10,
          "weight": 500.00,
          "imageUrl": "string",
          "optionValues": [
            {
              "id": 1,
              "optionId": 1,
              "optionName": "Size",
              "value": "40"
            }
          ],
          "createdAt": "2026-11-29T19:00:00",
          "updatedAt": "2026-11-29T19:00:00"
        }
      ],
      "createdAt": "2026-11-29T19:00:00",
      "updatedAt": "2026-11-29T19:00:00"
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 400 Bad Request:**
  ```json
  {
    "success": false,
    "message": "Validation failed / bad request",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika bukan `ROLE_ADMIN`.
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "Category not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 409 Conflict:**
  ```json
  {
    "success": false,
    "message": "Product variant with SKU 'SKU-001' already exists",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Update Product
### `PUT /api/admin/products/{id}`
- **Access:** Admin (`ROLE_ADMIN`)
- **Request:**
  Header: `Authorization: Bearer <token>`
  Path: `id`
  ```json
  {
    "name": "string",
    "description": "string",
    "categoryId": 1,
    "options": [
      {
        "name": "Size",
        "values": ["40"]
      }
    ],
    "variants": [
      {
        "sku": "SKU-001",
        "price": 500000.00,
        "stock": 10,
        "weight": 500.00,
        "imageUrl": "string",
        "variantOptions": [
          {
            "optionName": "Size",
            "value": "40"
          }
        ]
      }
    ]
  }
  ```
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Product updated successfully",
    "data": {
      "id": 1,
      "name": "string",
      "description": "string",
      "categoryId": 1,
      "categoryName": "string",
      "options": [],
      "variants": [],
      "createdAt": "2026-11-29T19:00:00",
      "updatedAt": "2026-11-29T19:00:00"
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 400 Bad Request:**
  ```json
  {
    "success": false,
    "message": "Validation failed",
    "data": {
      "field": "error message"
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika bukan `ROLE_ADMIN`.
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "Product or Category not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Delete Product
### `DELETE /api/admin/products/{id}`
- **Access:** Admin (`ROLE_ADMIN`)
- **Request:**
  Header: `Authorization: Bearer <token>`
  Path: `id`
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Product deleted successfully",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika bukan `ROLE_ADMIN`.
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "Product not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Get Product Variants (Admin)
### `GET /api/admin/products/{productId}/variants`
- **Access:** Admin (`ROLE_ADMIN`)
- **Request:**
  Header: `Authorization: Bearer <token>`
  Path: `productId`
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Product variants fetched successfully",
    "data": [
      {
        "id": 1,
        "productId": 1,
        "productName": "string",
        "sku": "SKU-001",
        "price": 500000.00,
        "stock": 10,
        "weight": 500.00,
        "imageUrl": "string",
        "optionValues": [
          {
            "id": 1,
            "optionId": 1,
            "optionName": "Size",
            "value": "40"
          }
        ],
        "createdAt": "2026-11-29T19:00:00",
        "updatedAt": "2026-11-29T19:00:00"
      }
    ],
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika bukan `ROLE_ADMIN`.
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "Product not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Add Product Variant
### `POST /api/admin/products/{productId}/variants`
- **Access:** Admin (`ROLE_ADMIN`)
- **Request:**
  Header: `Authorization: Bearer <token>`
  Path: `productId`
  ```json
  {
    "sku": "SKU-002",
    "price": 500000.00,
    "stock": 10,
    "weight": 500.00,
    "imageUrl": "string",
    "variantOptions": [
      {
        "optionId": 1,
        "optionName": "Size",
        "value": "41"
      }
    ]
  }
  ```
- **Response - 201 Created:**
  ```json
  {
    "success": true,
    "message": "Product variant added successfully",
    "data": {
      "id": 2,
      "productId": 1,
      "productName": "string",
      "sku": "SKU-002",
      "price": 500000.00,
      "stock": 10,
      "weight": 500.00,
      "imageUrl": "string",
      "optionValues": [
        {
          "id": 2,
          "optionId": 1,
          "optionName": "Size",
          "value": "41"
        }
      ],
      "createdAt": "2026-11-29T19:00:00",
      "updatedAt": "2026-11-29T19:00:00"
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 400 Bad Request:**
  ```json
  {
    "success": false,
    "message": "Validation failed / bad request",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika bukan `ROLE_ADMIN`.
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "Product not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 409 Conflict:**
  ```json
  {
    "success": false,
    "message": "Duplicate SKU or option combination",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Get Variant Detail (Admin)
### `GET /api/admin/variants/{id}`
- **Access:** Admin (`ROLE_ADMIN`)
- **Request:**
  Header: `Authorization: Bearer <token>`
  Path: `id`
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Product variant fetched successfully",
    "data": {
      "id": 1,
      "productId": 1,
      "productName": "string",
      "sku": "SKU-001",
      "price": 500000.00,
      "stock": 10,
      "weight": 500.00,
      "imageUrl": "string",
      "optionValues": [
        {
          "id": 1,
          "optionId": 1,
          "optionName": "Size",
          "value": "40"
        }
      ],
      "createdAt": "2026-11-29T19:00:00",
      "updatedAt": "2026-11-29T19:00:00"
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika bukan `ROLE_ADMIN`.
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "ProductVariant not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Update Product Variant
### `PUT /api/admin/variants/{id}`
- **Access:** Admin (`ROLE_ADMIN`)
- **Request:**
  Header: `Authorization: Bearer <token>`
  Path: `id`
  ```json
  {
    "sku": "SKU-001",
    "price": 550000.00,
    "stock": 15,
    "weight": 500.00,
    "imageUrl": "string",
    "variantOptions": [
      {
        "optionId": 1,
        "optionName": "Size",
        "value": "40"
      }
    ]
  }
  ```
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Product variant updated successfully",
    "data": {
      "id": 1,
      "productId": 1,
      "productName": "string",
      "sku": "SKU-001",
      "price": 550000.00,
      "stock": 15,
      "weight": 500.00,
      "imageUrl": "string",
      "optionValues": [
        {
          "id": 1,
          "optionId": 1,
          "optionName": "Size",
          "value": "40"
        }
      ],
      "createdAt": "2026-11-29T19:00:00",
      "updatedAt": "2026-11-29T19:00:00"
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 400 Bad Request:**
  ```json
  {
    "success": false,
    "message": "Validation failed / bad request",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika bukan `ROLE_ADMIN`.
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "ProductVariant not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 409 Conflict:**
  ```json
  {
    "success": false,
    "message": "Duplicate SKU or option combination",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Delete Product Variant
### `DELETE /api/admin/variants/{id}`
- **Access:** Admin (`ROLE_ADMIN`)
- **Request:**
  Header: `Authorization: Bearer <token>`
  Path: `id`
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Product variant deleted successfully",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 400 Bad Request:**
  ```json
  {
    "success": false,
    "message": "Cannot delete the last variant of an active product",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika bukan `ROLE_ADMIN`.
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "ProductVariant not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 409 Conflict:**
  ```json
  {
    "success": false,
    "message": "Cannot delete variant because it is associated with existing orders",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Get All Categories
### `GET /api/categories`
- **Access:** Public
- **Request:** `-`
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Categories fetched successfully",
    "data": [
      {
        "id": 1,
        "name": "string",
        "productCount": 1,
        "createdAt": "2026-11-29T19:00:00"
      }
    ],
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Create Category
### `POST /api/admin/categories`
- **Access:** Admin (`ROLE_ADMIN`)
- **Request:**
  Header: `Authorization: Bearer <token>`
  ```json
  {
    "name": "string"
  }
  ```
- **Response - 201 Created:**
  ```json
  {
    "success": true,
    "message": "Category created successfully",
    "data": {
      "id": 1,
      "name": "string",
      "productCount": 0,
      "createdAt": "2026-11-29T19:00:00"
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 400 Bad Request:**
  ```json
  {
    "success": false,
    "message": "Category name already exists / validation failed",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika bukan `ROLE_ADMIN`.

---

### Update Category
### `PUT /api/admin/categories/{id}`
- **Access:** Admin (`ROLE_ADMIN`)
- **Request:**
  Header: `Authorization: Bearer <token>`
  Path: `id`
  ```json
  {
    "name": "string"
  }
  ```
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Category updated successfully",
    "data": {
      "id": 1,
      "name": "string",
      "productCount": 1,
      "createdAt": "2026-11-29T19:00:00"
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 400 Bad Request:**
  ```json
  {
    "success": false,
    "message": "Category name already exists / validation failed",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika bukan `ROLE_ADMIN`.
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "Category not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Delete Category
### `DELETE /api/admin/categories/{id}`
- **Access:** Admin (`ROLE_ADMIN`)
- **Request:**
  Header: `Authorization: Bearer <token>`
  Path: `id`
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Category deleted successfully",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 400 Bad Request:**
  ```json
  {
    "success": false,
    "message": "Cannot delete category that still has products",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika bukan `ROLE_ADMIN`.
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "Category not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Get Cart
### `GET /api/cart`
- **Access:** User & Admin (Authenticated)
- **Request:**
  Header: `Authorization: Bearer <token>`
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Cart fetched successfully",
    "data": {
      "items": [
        {
          "id": 1,
          "variantId": 1,
          "productId": 1,
          "productName": "string",
          "sku": "SKU-001",
          "price": 500000.00,
          "imageUrl": "string",
          "variantOptions": [
            {
              "id": 1,
              "optionId": 1,
              "optionName": "Size",
              "value": "40"
            }
          ],
          "quantity": 2,
          "subtotal": 1000000.00
        }
      ],
      "totalItems": 1,
      "totalPrice": 1000000.00
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika belum login.
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "User not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Add Item to Cart
### `POST /api/cart/items`
- **Access:** User & Admin (Authenticated)
- **Request:**
  Header: `Authorization: Bearer <token>`
  ```json
  {
    "variantId": 1,
    "quantity": 1
  }
  ```
- **Response - 201 Created:**
  ```json
  {
    "success": true,
    "message": "Item added to cart",
    "data": {
      "id": 1,
      "variantId": 1,
      "productId": 1,
      "productName": "string",
      "sku": "SKU-001",
      "price": 500000.00,
      "imageUrl": "string",
      "variantOptions": [
        {
          "id": 1,
          "optionId": 1,
          "optionName": "Size",
          "value": "40"
        }
      ],
      "quantity": 1,
      "subtotal": 500000.00
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 400 Bad Request:**
  ```json
  {
    "success": false,
    "message": "Stok tidak mencukupi",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika belum login.
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "ProductVariant or User not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Update Cart Item
### `PUT /api/cart/items/{itemId}`
- **Access:** User & Admin (Authenticated)
- **Request:**
  Header: `Authorization: Bearer <token>`
  Path: `itemId`
  ```json
  {
    "quantity": 2
  }
  ```
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Cart item updated successfully",
    "data": {
      "id": 1,
      "variantId": 1,
      "productId": 1,
      "productName": "string",
      "sku": "SKU-001",
      "price": 500000.00,
      "imageUrl": "string",
      "variantOptions": [
        {
          "id": 1,
          "optionId": 1,
          "optionName": "Size",
          "value": "40"
        }
      ],
      "quantity": 2,
      "subtotal": 1000000.00
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 400 Bad Request:**
  ```json
  {
    "success": false,
    "message": "Stok tidak mencukupi",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika belum login.
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "CartItem, ProductVariant, or User not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Remove Cart Item
### `DELETE /api/cart/items/{itemId}`
- **Access:** User & Admin (Authenticated)
- **Request:**
  Header: `Authorization: Bearer <token>`
  Path: `itemId`
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Item removed from cart",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika belum login.
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "CartItem or User not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Checkout
### `POST /api/orders/checkout`
- **Access:** User & Admin (Authenticated)
- **Request:**
  Header: `Authorization: Bearer <token>`
  ```json
  {
    "shippingAddress": "string"
  }
  ```
- **Response - 201 Created:**
  ```json
  {
    "success": true,
    "message": "Checkout berhasil",
    "data": {
      "id": 1,
      "orderNumber": "ORD-20261129-12345678",
      "totalPrice": 1000000.00,
      "status": "PENDING",
      "shippingAddress": "string",
      "items": [
        {
          "id": 1,
          "variantId": 1,
          "productId": 1,
          "productName": "string",
          "variantAttributes": "Size: 40",
          "quantity": 2,
          "priceAtPurchase": 500000.00,
          "subtotal": 1000000.00
        }
      ],
      "createdAt": "2026-11-29T19:00:00"
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 400 Bad Request:**
  ```json
  {
    "success": false,
    "message": "Keranjang kosong / stok tidak mencukupi",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika belum login.
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "ProductVariant or User not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Get My Orders
### `GET /api/orders`
- **Access:** User & Admin (Authenticated)
- **Request:**
  Header: `Authorization: Bearer <token>`
  Query: `page`, `size`, `sort`
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Berhasil mengambil daftar pesanan",
    "data": {
      "content": [
        {
          "id": 1,
          "orderNumber": "ORD-20261129-12345678",
          "totalPrice": 1000000.00,
          "status": "PENDING",
          "shippingAddress": "string",
          "items": [
            {
              "id": 1,
              "variantId": 1,
              "productId": 1,
              "productName": "string",
              "variantAttributes": "Size: 40",
              "quantity": 2,
              "priceAtPurchase": 500000.00,
              "subtotal": 1000000.00
            }
          ],
          "createdAt": "2026-11-29T19:00:00"
        }
      ],
      "pageable": {},
      "totalElements": 1,
      "totalPages": 1
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika belum login.
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "User not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Get My Order Detail
### `GET /api/orders/{orderId}`
- **Access:** User & Admin (Authenticated)
- **Request:**
  Header: `Authorization: Bearer <token>`
  Path: `orderId`
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Berhasil mengambil detail pesanan",
    "data": {
      "id": 1,
      "orderNumber": "ORD-20261129-12345678",
      "totalPrice": 1000000.00,
      "status": "PENDING",
      "shippingAddress": "string",
      "items": [
        {
          "id": 1,
          "variantId": 1,
          "productId": 1,
          "productName": "string",
          "variantAttributes": "Size: 40",
          "quantity": 2,
          "priceAtPurchase": 500000.00,
          "subtotal": 1000000.00
        }
      ],
      "createdAt": "2026-11-29T19:00:00"
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika belum login.
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "Order or User not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Get All Orders
### `GET /api/admin/orders`
- **Access:** Admin (`ROLE_ADMIN`)
- **Request:**
  Header: `Authorization: Bearer <token>`
  Query: `page`, `size`, `sort`
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Berhasil mengambil semua pesanan",
    "data": {
      "content": [
        {
          "id": 1,
          "orderNumber": "ORD-20261129-12345678",
          "totalPrice": 1000000.00,
          "status": "PENDING",
          "shippingAddress": "string",
          "items": [
            {
              "id": 1,
              "variantId": 1,
              "productId": 1,
              "productName": "string",
              "variantAttributes": "Size: 40",
              "quantity": 2,
              "priceAtPurchase": 500000.00,
              "subtotal": 1000000.00
            }
          ],
          "createdAt": "2026-11-29T19:00:00"
        }
      ],
      "pageable": {},
      "totalElements": 1,
      "totalPages": 1
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika bukan `ROLE_ADMIN`.

---

### Get Order Detail (Admin)
### `GET /api/admin/orders/{orderId}`
- **Access:** Admin (`ROLE_ADMIN`)
- **Request:**
  Header: `Authorization: Bearer <token>`
  Path: `orderId`
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Berhasil mengambil detail pesanan",
    "data": {
      "id": 1,
      "orderNumber": "ORD-20261129-12345678",
      "totalPrice": 1000000.00,
      "status": "PENDING",
      "shippingAddress": "string",
      "items": [
        {
          "id": 1,
          "variantId": 1,
          "productId": 1,
          "productName": "string",
          "variantAttributes": "Size: 40",
          "quantity": 2,
          "priceAtPurchase": 500000.00,
          "subtotal": 1000000.00
        }
      ],
      "createdAt": "2026-11-29T19:00:00"
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika bukan `ROLE_ADMIN`.
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "Order not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---

### Update Order Status
### `PUT /api/admin/orders/{orderId}/status`
- **Access:** Admin (`ROLE_ADMIN`)
- **Request:**
  Header: `Authorization: Bearer <token>`
  Path: `orderId`
  ```json
  {
    "status": "PROCESSING"
  }
  ```
- **Response - 200 OK:**
  ```json
  {
    "success": true,
    "message": "Berhasil mengupdate status pesanan",
    "data": {
      "id": 1,
      "orderNumber": "ORD-20261129-12345678",
      "totalPrice": 1000000.00,
      "status": "PROCESSING",
      "shippingAddress": "string",
      "items": [
        {
          "id": 1,
          "variantId": 1,
          "productId": 1,
          "productName": "string",
          "variantAttributes": "Size: 40",
          "quantity": 2,
          "priceAtPurchase": 500000.00,
          "subtotal": 1000000.00
        }
      ],
      "createdAt": "2026-11-29T19:00:00"
    },
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 400 Bad Request:**
  ```json
  {
    "success": false,
    "message": "Status tidak valid / transisi status tidak diizinkan",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```
- **Response - 403 Forbidden:** Akses ditolak jika bukan `ROLE_ADMIN`.
- **Response - 404 Not Found:**
  ```json
  {
    "success": false,
    "message": "Order not found",
    "data": null,
    "timestamp": "2026-11-29T19:00:00"
  }
  ```

---