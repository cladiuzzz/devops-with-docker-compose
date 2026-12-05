FROM ubuntu:24.04

WORKDIR /usr/src/app

EXPOSE 5001

RUN apt-get update && apt-get install -y curl xz-utils ca-certificates && \
    ARCH=$(dpkg --print-architecture) && \
    NODE_ARCH=$([ "$ARCH" = "arm64" ] && echo "arm64" || echo "x64") && \
    curl -fsSL "https://nodejs.org/dist/v16.20.2/node-v16.20.2-linux-${NODE_ARCH}.tar.xz" | tar -xJ -C /usr/local --strip-components=1 && \
    rm -rf /var/lib/apt/lists/*

COPY package*.json ./
RUN npm install

COPY . .

ARG REACT_APP_BACKEND_URL=http://localhost:8080
ENV REACT_APP_BACKEND_URL=$REACT_APP_BACKEND_URL
RUN npm run build && npm install -g serve@13

CMD ["serve", "-s", "-l", "5001", "build"]
