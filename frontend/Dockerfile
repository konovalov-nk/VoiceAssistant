FROM node:18-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./
RUN npm install && npm install uuid

# Copy source code (web app only, skip Tauri)
COPY src/ ./src/
COPY public/ ./public/
COPY index.html ./
COPY tsconfig.json ./
COPY tsconfig.node.json ./
COPY vite.config.ts ./

# Expose Vite dev server port (matching vite.config.ts)
EXPOSE 1420

# Run Vite dev server (web app only)
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]
