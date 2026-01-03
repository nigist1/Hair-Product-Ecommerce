# Deployment Guide for Render

## Issues Fixed

### 1. **Frontend API URL Configuration**
- **Problem**: The frontend was hardcoded to use `http://localhost:3000` in production, which doesn't work on Render.
- **Fix**: Updated `frontend/src/services/api.js` to:
  - Use `VITE_API_URL` environment variable if set
  - Use relative paths (same origin) in production
  - Fall back to localhost only in development

### 2. **Database Connection Error Handling**
- **Problem**: Database connection errors were logged but didn't exit the process, causing silent failures.
- **Fix**: Updated `config/database.js` to:
  - Properly validate `MONGODB_URI` environment variable
  - Exit with error code 1 on connection failure
  - Provide helpful error messages

### 3. **Static File Serving**
- **Problem**: Server wasn't serving the built frontend files in production.
- **Fix**: Updated `server.js` to:
  - Serve static files from `frontend/dist` in production
  - Handle React routing by serving `index.html` for non-API routes

### 4. **CORS Configuration**
- **Problem**: CORS was set to allow all origins without proper production configuration.
- **Fix**: Updated CORS to:
  - Allow specific frontend URL from environment variable
  - Support multiple origins in development

## Render Deployment Steps

### Step 1: Set Environment Variables

In your Render dashboard, go to your service → Environment and add:

1. **MONGODB_URI** (Required)
   - Your MongoDB Atlas connection string
   - Format: `mongodb+srv://username:password@cluster.mongodb.net/database_name?retryWrites=true&w=majority`
   - Make sure your MongoDB Atlas Network Access allows connections from anywhere (0.0.0.0/0) or Render's IPs

2. **NODE_ENV** (Required)
   - Set to: `production`

3. **VITE_API_URL** (Optional - only if frontend and backend are separate)
   - If deploying frontend and backend separately, set this to your backend URL
   - Example: `https://your-backend.onrender.com`
   - If deploying together (recommended), leave this unset

4. **FRONTEND_URL** (Optional)
   - Your frontend URL if deploying separately
   - Example: `https://your-frontend.onrender.com`

5. **JWT_SECRET** (If you have authentication)
   - A secure random string for JWT token signing

### Step 2: Build Command

In Render, set the **Build Command** to:
```bash
npm install && npm run build
```

This will:
1. Install backend dependencies
2. Install frontend dependencies
3. Build the frontend React app

### Step 3: Start Command

Set the **Start Command** to:
```bash
npm start
```

### Step 4: Verify Deployment

1. Check the Render logs to ensure:
   - ✅ MongoDB connection is successful
   - ✅ Server is running on the correct port
   - ✅ Frontend build completed successfully

2. Test your application:
   - Visit your Render URL
   - Check browser console for any errors
   - Try fetching products from the `/products` endpoint

## Troubleshooting

### Products Not Loading

1. **Check Browser Console**
   - Open Developer Tools (F12)
   - Look for network errors or CORS issues
   - Check if API calls are going to the correct URL

2. **Check Render Logs**
   - Go to your Render service → Logs
   - Look for MongoDB connection errors
   - Check for any server errors

3. **Verify Environment Variables**
   - Ensure `MONGODB_URI` is set correctly
   - Ensure `NODE_ENV` is set to `production`
   - Check that MongoDB Atlas allows connections from Render

4. **Test API Endpoints Directly**
   - Try accessing: `https://your-app.onrender.com/health`
   - Try accessing: `https://your-app.onrender.com/products`
   - These should return JSON responses

### Common Issues

**Issue**: "Cannot GET /"
- **Solution**: Make sure `NODE_ENV=production` is set and frontend is built

**Issue**: "MongoDB connection error"
- **Solution**: 
  - Verify `MONGODB_URI` is correct
  - Check MongoDB Atlas Network Access settings
  - Ensure database name is included in connection string

**Issue**: "CORS error"
- **Solution**: 
  - Set `FRONTEND_URL` environment variable
  - Or ensure frontend and backend are on the same domain

**Issue**: "Products array is empty"
- **Solution**: 
  - Run the seed script: `npm run seed:products` (you may need to SSH into Render or run locally with production DB)
  - Or manually add products through your admin interface

## Database Seeding

If your database is empty, you need to seed it with products. You can:

1. **Option 1**: Run seed script locally (pointing to production DB)
   ```bash
   MONGODB_URI=your_production_uri npm run seed:products
   ```

2. **Option 2**: Add products through your admin interface (if available)

3. **Option 3**: Use MongoDB Compass or Atlas UI to add products directly

## Additional Notes

- Render automatically assigns a port via `process.env.PORT`
- The server listens on this port automatically
- Make sure your MongoDB Atlas cluster is running and accessible
- Consider setting up a MongoDB database backup strategy

