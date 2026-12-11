#### Dockerfile must contain the runtime (node), source-code, dependencies, build commands, and the command to run the application.

# Use Node.js 22
FROM node:22-alpine

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy the application source code
COPY . .

# Build NestJS application
RUN npm run build

# Expose application port (this line is just for documentation)
EXPOSE 3000

# Start the application
CMD ["node", "dist/main.js"]
