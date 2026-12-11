# 35. How do you structure a project with 50+ Route Controllers?

## Overview

When an Express app grows to 50+ controllers, putting everything in `routes/` and `controllers/` folders becomes hard to navigate. The industry-standard solution is **feature-based (domain-driven) modular architecture** combined with **layered separation** (`Router -> Controller -> Service -> Repository/Model`).

---

## Recommended Folder Structure

```text
src/
├── app.js                  # Express app setup (middlewares, healthcheck, error handler)
├── server.js               # HTTP server bootstrap & graceful shutdown
├── config/                 # Env validation, DB, Redis, logger
├── middlewares/            # Shared middlewares (auth, rbac, validate, errorHandler)
├── utils/                  # AppError, helpers
└── modules/                # Feature modules (each owns its routes, controller, service, schema)
    ├── index.js            # Auto-mounts or registers all module routers under /api/v1
    ├── auth/
    │   ├── auth.routes.js
    │   ├── auth.controller.js
    │   ├── auth.service.js
    │   └── auth.schema.js
    ├── users/
    │   ├── users.routes.js
    │   ├── users.controller.js
    │   ├── users.service.js
    │   └── users.repository.js
    └── orders/
        └── ...
```

---

## Responsibilities of Each Layer
- **Routes (`*.routes.js`)**: Maps HTTP methods/paths to middlewares (`authenticate`, `validate`) and controller methods.
- **Controller (`*.controller.js`)**: Extracts `req.params/query/body`, calls the Service, and formats the HTTP response (`res.status(200).json(...)`). **No business logic or raw DB queries here.**
- **Service (`*.service.js`)**: Pure business logic, transactions, and orchestration. Framework-agnostic (easy to unit test without `req`/`res`).
- **Repository/Model**: Database queries.

---

## Code Example (Central Router Registry)

```javascript
// src/modules/index.js
const express = require("express");
const authRoutes = require("./auth/auth.routes");
const userRoutes = require("./users/users.routes");
const orderRoutes = require("./orders/orders.routes");

const apiRouter = express.Router();

apiRouter.use("/auth", authRoutes);
apiRouter.use("/users", userRoutes);
apiRouter.use("/orders", orderRoutes);

module.exports = apiRouter;

// src/app.js
const app = express();
app.use(express.json());
app.use("/api/v1", apiRouter);
```
