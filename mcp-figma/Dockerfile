FROM node:20-alpine

WORKDIR /app

RUN npm install -g figma-developer-mcp

RUN addgroup -S mcp && adduser -S mcp -G mcp
USER mcp

EXPOSE 3000

CMD ["figma-developer-mcp", "--port", "3000", "--host", "0.0.0.0"]
