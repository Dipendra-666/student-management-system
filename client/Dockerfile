# Use Node.js image
FROM node:18

# Set working directory
WORKDIR /app

# Copy dependency files and install
COPY package.json package-lock.json* ./
RUN npm install

# Copy rest of the frontend code
COPY . .

# Build the React app
RUN npm run build

# Use a lightweight NGINX image to serve the build
FROM nginx:alpine
COPY --from=0 /app/build /usr/share/nginx/html

# Expose port 80
EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
