# Use official Node.js LTS base image
FROM node:18

# Set working directory
WORKDIR /usr/src/app

# Copy package.json and install dependencies
COPY package*.json ./
RUN npm install --production

# Copy the rest of the application code
COPY . .

# Expose the port (same as in Jenkinsfile -> Swarm publish 3000:3000)
EXPOSE 3000

# Start the application
CMD ["npm", "start"]

