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
docker build -t lambda-express:latest . 
```
![image](https://github.com/JanithDisanayake/Web-API/assets/98578391/0537f03a-631e-44b5-aaad-93d5a7661a99)


## Upload Image to ECR
1. Create a **ECR**
* ECR is Elastic Container Registory in AWS
* go to ECR and create a private repository

![image](https://github.com/JanithDisanayake/Web-API/assets/98578391/962c5679-64a4-44df-b024-97109b2e2740)

2. Upload the Image that you build locally
* go inside of the repository
* click _View push commands_
 
![image](https://github.com/JanithDisanayake/Web-API/assets/98578391/bf09f8e0-cd79-421c-8b1c-76642f08fe75)

3. Login first
```bash
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 144901196852.dkr.ecr.us-east-1.amazonaws.com
```
![image](https://github.com/JanithDisanayake/Web-API/assets/98578391/893375a2-a9ed-43fe-bfb9-d2241262ad4f)

4. Tag the image
* you build the image previously no need to build it again if you use another name that different from this repostiry
```bash
docker tag lambda-express:latest 144901196852.dkr.ecr.us-east-1.amazonaws.com/lambda-express:latest
```

5. Push the image into ECR
```bash
docker push 144901196852.dkr.ecr.us-east-1.amazonaws.com/lambda-express:latest
```
![image](https://github.com/JanithDisanayake/Web-API/assets/98578391/51f7bade-599a-46f4-b11e-30edc8b9140d)


## Deploy Image on Lambda

1. Create a Lambda function

![image](https://github.com/JanithDisanayake/Web-API/assets/98578391/b42bc89d-eee3-4a14-9105-47e0df517013)

2. Select option as Container Image

![image](https://github.com/JanithDisanayake/Web-API/assets/98578391/41f03288-5a9a-4b4b-995c-b395e2bfcbaa)

3. Function Name

![image](https://github.com/JanithDisanayake/Web-API/assets/98578391/ceb81073-ccfe-4e42-b4c4-cf6b47d8ebb4)

4. Container Image URI
* Click Browse images 
![image](https://github.com/JanithDisanayake/Web-API/assets/98578391/99f0bd04-1636-4b75-b0ec-e8e4123ee39f)

* Select your private repository and Image that you created
![image](https://github.com/JanithDisanayake/Web-API/assets/98578391/7bb28b2d-a12a-404c-ae43-a0daa5ed056c)

5. Keep other settings as default and create the function

6. Goto configurations and create a `Function URL`

![image](https://github.com/JanithDisanayake/Web-API/assets/98578391/da4c3517-1e55-4502-b090-1329152815be)

7. Make sure to select the `Auth type` as `NONE`

![image](https://github.com/JanithDisanayake/Web-API/assets/98578391/77f2f0eb-a056-458f-84bd-9364c4a11657)

<div align="center">
<br><br><br><br>
<h1> Congratulations 🎉 Just now you deployed you app </h1>
<p> click your <b>Function URL<b> and enjoy </p>
<p> happy coding ! </p>
</div>