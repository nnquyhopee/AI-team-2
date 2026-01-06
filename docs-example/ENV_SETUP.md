# Environment Variables Setup

## Required Environment Variables

Create a `.env` file in the project root (or `apps/api/.env`) with the following variables:

```env
# Application
NODE_ENV=development
PORT=3000

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/berth_management

# Redis (optional, for caching/sessions)
REDIS_URL=redis://localhost:6379

# JWT Authentication
JWT_SECRET=your-jwt-secret-key-change-this-in-production
JWT_REFRESH_SECRET=your-jwt-refresh-secret-key-change-this-in-production
JWT_ACCESS_EXPIRY=1h
JWT_REFRESH_EXPIRY=7d

# Frontend
FRONTEND_URL=http://localhost:5173

# CORS (comma-separated origins)
CORS_ORIGINS=http://localhost:5173,http://localhost:3000
```

## Environment File Priority

The application looks for `.env` files in this order (first found is used):

1. `../../.env.local` (project root)
2. `../../.env` (project root)
3. `.env.local` (apps/api directory)
4. `.env` (apps/api directory)

## Quick Setup

1. Copy the template above to `.env` in project root
2. Generate secure secrets:
   ```bash
   # Generate JWT_SECRET
   openssl rand -base64 32
   
   # Generate JWT_REFRESH_SECRET (use a different value)
   openssl rand -base64 32
   ```
3. Update `DATABASE_URL` with your PostgreSQL credentials
4. Restart the application

## Security Notes

- **Never commit `.env` files to git**
- Use different secrets for `JWT_SECRET` and `JWT_REFRESH_SECRET`
- In production, use environment variables or secrets management (AWS Secrets Manager, etc.)
- Rotate secrets every 90 days

