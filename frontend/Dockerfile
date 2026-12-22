FROM node:22-bookworm-slim AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci --no-audit --no-fund
COPY . .
RUN npm run build

FROM alpine:3.22
COPY --from=build /app/build /app/build
CMD ["cp", "-r", "/app/build/.", "/static/"]
