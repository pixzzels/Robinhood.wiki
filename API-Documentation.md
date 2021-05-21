# API Routes
- This web app uses the following API routes to dynamically update the page to create a single-page app-like feel for the user for specific features.

## Dashboard/Portfolio
#### A logged in user can view their portfolio, create, edit, and delete watchlists.
- GET /api/user/:id
- GET /api/transactions
- GET /api/portfolio
- GET /api/watchlists/:id
- POST /api/watchlists
- PUT /api/watchlists/:id
- DELETE /api/watchlists/:id

## Stock Detail
#### A logged in user purchase or sell stock.
- GET /api/stocks/:id
- POST /api/transactions/:id
- PUT /api/transactions/:id
- DELETE /api/transactions/:id