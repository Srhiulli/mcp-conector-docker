FROM node:20-alpine

WORKDIR /app

RUN npm install -g @aashari/mcp-server-atlassian-jira mcp-proxy

RUN addgroup -S mcp && adduser -S mcp -G mcp
USER mcp

EXPOSE 3001

CMD ["mcp-proxy", "--transport", "sse", "--port", "3001", "--", "mcp-atlassian-jira"]
