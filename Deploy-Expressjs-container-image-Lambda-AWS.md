<div align="center">
<img src="https://cdn.worldvectorlogo.com/logos/docker-3.svg" width='300' height='100'/>
<br><br>
<img src="https://avatars.githubusercontent.com/u/5658226?s=200&v=4" width='100'/> 
&emsp;&emsp;&emsp;&emsp;
<img src="https://upload.wikimedia.org/wikipedia/commons/5/5c/Amazon_Lambda_architecture_logo.svg" width='100'/>
<br>
<img src="https://nodejs.org/static/logos/nodejsStackedLight.svg" width='50'/>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
<img src="https://upload.wikimedia.org/wikipedia/commons/9/93/Amazon_Web_Services_Logo.svg" width='50'/>
<br>
</div>

# Introdction

If you want to build a application but you don't want to buy and maintain server the best option is `Lambda`. You still can use `.zip` file to create a **Expressjs Lambda** but that is not a best practice to do as a developer. In this scenario you can use `Container Image` to create a server.

## Resources

* [**`Base Image`**](https://hub.docker.com/r/amazon/aws-lambda-nodejs)
* [**`Documentation`**](https://docs.aws.amazon.com/lambda/latest/dg/nodejs-image.html#nodejs-image-clients)

# 📚 Steps

## Create Express app

1. Create Directory for application
```bash
mkdir lambda-express
cd lambda-express
```

2. Initialization
```bash
npm init
```

3. Install [Express](https://www.npmjs.com/package/express)
```bash
npm install express
```

4. Install [serverless-http](https://www.npmjs.com/package/serverless-http)
```bash
npm install serverless-http
```

## Application implementation

1. **app.js file** => (_lambda-express/app.js_)
```javascript
const express = require('express');
const serverless = require('serverless-http');
const app = express();

app.use(express.json());

app.get('/', (req, res) => {
        console.log("/ endpoint is reached");
        res.send('Hello World!');
});

app.get('/hello', (req, res) => {
        console.log("/ endpoint is reached");
        res.send('Hello from Lambda!');
});

module.exports.handler = serverless(app);
```

2. **package.json** => (_lambda-express/app.js_)
```json
{
  "name": "example",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "start": "node app.js"
  },
  "author": "janith",
  "license": "ISC",
  "description": "",
  "dependencies": {
    "express": "^4.19.2",
    "serverless-http": "^3.2.0"
  }
}
```

3. Check all the npm packages are available or not
```bash
npm ls 
```
```bash
## result
example@1.0.0 /home/janith/TEST/example
├── express@4.19.2
└── serverless-http@3.2.0
```

## Create a docker image

1. Docker file
```Dockerfile
# Use the official AWS Lambda Node.js base image
FROM amazon/aws-lambda-nodejs

# Copy function code
COPY package*.json ${LAMBDA_TASK_ROOT}
COPY node_modules ${LAMBDA_TASK_ROOT}
COPY app.js ${LAMBDA_TASK_ROOT}
RUN npm install

# Command to run the Lambda function
CMD ["app.handler"]
```

2. Confirm installation
```bash
npm install
```

3. Build the Image
* make sure you are in the same directory that `Dockerfile` file is located
```bash
docker build -t web-api:latest . 
```

## Deploy on AWS