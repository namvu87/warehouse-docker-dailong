FROM node:20-alpine

# Set working directory
WORKDIR /app

# Install dependencies
RUN npm install -g npm@latest

# Copy package files
COPY frontend/package*.json ./

# Install dependencies
RUN npm ci

# Expose port 5173
EXPOSE 5173

# Start development server
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]

