FROM node:26.13.1-slim

WORKDIR /app

# Copy dependency files first for better caching
COPY package.json package-lock.json ./

# Install production dependencies only
RUN npm ci --omit=dev

# Copy application source code
COPY --chown=node:node src ./src

ENV NODE_ENV=production
ENV PORT=3000

EXPOSE 3000

# Run as a non-root user
USER node

CMD ["node", "src/server.js"]