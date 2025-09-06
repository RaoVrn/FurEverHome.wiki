# 🚀 Deployment Guide

## Docker Deployment
```bash
docker-compose up -d
```


## Manual Deployment

1. **Build Frontend**

```bash
cd client
npm run build
```

2. **Run Backend**

```bash
cd backend
npm start
```

3. **Environment Variables**

```bash
NODE_ENV=production
MONGODB_URI=your_prod_uri
JWT_SECRET=your_secret
```