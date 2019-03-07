```dockerfile
FROM alpine

# Installs latest Chromium (71) package.
RUN apk update && apk upgrade && \
    echo @edge http://nl.alpinelinux.org/alpine/edge/community >> /etc/apk/repositories && \
    echo @edge http://nl.alpinelinux.org/alpine/edge/main >> /etc/apk/repositories && \
    apk add --no-cache \
      chromium@edge \
      harfbuzz@edge \
      nss@edge \
      nodejs \
      nodejs-npm

ENV PUPPETEER_SKIP_CHROMIUM_DOWNLOAD true
ENV NO_SANDBOX true
RUN npm install wendigo && npm cache clean --force
```


Using official image

```dockerfile
FROM angrykoala/wendigo

# Using a workdir for your app
WORKDIR /app

COPY package*.json .
# Copies wendigo dependency from official image
RUN mv /node_modules .
# Install your app dependencies (wendigo should be listed there)
RUN npm install

COPY . /app

CMD ["npm", "start"]
```