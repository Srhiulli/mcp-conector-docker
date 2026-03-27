FROM node:20-alpine

WORKDIR /app

RUN npm install -g mcp-remote

# Patch mcp-remote to listen on 0.0.0.0 instead of 127.0.0.1
# so Docker port mapping works on macOS
RUN sed -i 's/options.port, "127.0.0.1"/options.port, "0.0.0.0"/' \
    /usr/local/lib/node_modules/mcp-remote/dist/chunk-*.js

RUN addgroup -S mcp && adduser -S mcp -G mcp \
    && mkdir -p /home/mcp/.mcp-auth && chown mcp:mcp /home/mcp/.mcp-auth
USER mcp

EXPOSE 3002 8943

CMD ["mcp-remote", "https://mcp.jam.dev/mcp", "--callback-port", "8943"]
