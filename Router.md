Avatar for socialatm
Ray

routes.ts
 
statusphere
Current RepositoryCurrent Repository
 how to move the routes into separate files?



Context
— 2 items
Claude 3.5 Sonnet (New)
Here's a clean approach to organize the routes into separate files:

First, create a new directory structure:
mkdir -p src/routes/api

Copy

Execute

Create separate route files for logical groupings. For example:
import express from 'express'
import { handler, getSessionAgent } from './utils'
import { AppContext } from '#/index'

export const createAuthRouter = (ctx: AppContext) => {
  const router = express.Router()
  
  router.get('/login', handler(async (_req, res) => {
    return res.type("html").send(page(login({})))
  }))

  router.post('/login', handler(async (req, res) => {
    // Login logic from original file
  }))

  router.post('/logout', handler(async (req, res) => {
    // Logout logic from original file
  }))

  return router
}

Copy

Apply

auth.ts
import express from 'express'
import { handler, getSessionAgent } from './utils'
import { AppContext } from '#/index'

export const createStatusRouter = (ctx: AppContext) => {
  const router = express.Router()
  
  router.post('/status', handler(async (req, res) => {
    // Status posting logic from original file
  }))

  return router
}

Copy

Apply

status.ts
Create a utils file for shared functions:
export { handler, getSessionAgent } // Move the helper functions here

Copy

Apply

utils.ts
Update the main routes file:
import { createAuthRouter } from './auth'
import { createStatusRouter } from './status'
// Import other route modules

export const createRouter = (ctx: AppContext) => {
  const router = express.Router()
  router.use(limiter)

  // Static assets setup
  router.use('/public', express.static(path.join(__dirname, 'pages', 'public')))
  // Other static routes...

  // Mount sub-routers
  router.use(createAuthRouter(ctx))
  router.use(createStatusRouter(ctx))
  // Mount other route modules...

  return router
}

Copy

Apply

index.ts
This modular approach offers several benefits:

Each route group is in its own file for better maintainability
Shared utilities are centralized
Easier testing of individual route groups
Better code organization and separation of concerns
Simpler file navigation and debugging
You can group routes by feature (auth, status, profile) or by resource type (api, views, static). The main router then composes these sub-routers into a complete routing system.