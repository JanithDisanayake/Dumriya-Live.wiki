<div align="center">

<img src="https://avatars.githubusercontent.com/u/5658226?s=200&v=4" width='100'/> 
&emsp;&emsp;&emsp;&emsp;
<img src="https://upload.wikimedia.org/wikipedia/commons/5/5c/Amazon_Lambda_architecture_logo.svg" width='100'/>
<br>

<img src="https://nodejs.org/static/logos/nodejsStackedLight.svg" width='50'/>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
<img src="https://upload.wikimedia.org/wikipedia/commons/9/93/Amazon_Web_Services_Logo.svg" width='50'/>



</div>

# Introduction
 
Lambda is a AWS service that provides the **`server-less`** application that is easy to run application without maintaining server. It is not expensive and always free under **`1000 000`** requests. There is no need to use any other service in lambda you just can deploy with **`Function URL`**. In this demonstration I will provide the exact steps that you need to follow in order to deploy this application.

# Steps 📚

## Create a Node JS server 

1. Create Directory for application
```bash
mkdir lambda-express
cd lambda-express
```

2. Initialization
```bash
npm init
```

3. Install Express
```bash
npm install express
```

## Implementing application
* This is a simple 'Hello World' application here is the code 
1. Creating the file
```bash
touch index.js
```

2. Code of the application
```javascript
const express = require('express')
const serverless = require('serverless-http')
const app = express()
const port = 3003

app.use(express.json());

app.get('/', (req, res) => {
	res.send('Hello World!');
});



if(process.env.ENVIRONMENT === "lambda") {
	module.exports.handler = serverless(app);
} else {
	app.listen(port, () => {
		console.log(`Example app listening on port ${port}`)
	});
}
```

3. Test it is running on port 3003
```bash
node index.js
```

## Deploy on AWS 🚀
1. Create the .zip file 
```bash
zip -r lambda.zip node_modules index.js package.json
```
* you can use this command to create the zip file or you can download this file -> [lambda.zip](https://github.com/JanithDisanayake/Web-API/raw/dev/lambda.zip)

2. Create a Lambda function

![image](https://github.com/JanithDisanayake/Web-API/assets/98578391/06202c3b-7f1d-42b5-b4e2-757d42e0bcd9)
![image](https://github.com/JanithDisanayake/Web-API/assets/98578391/7f0a4aa2-e8e4-45a7-81dc-922d736811ee)
![image](https://github.com/JanithDisanayake/Web-API/assets/98578391/1aff7c28-3137-49e7-8c14-82e3c75a407e)
![image](https://github.com/JanithDisanayake/Web-API/assets/98578391/5f907984-025c-4086-afe0-e3631b039dc1)
![image](https://github.com/JanithDisanayake/Web-API/assets/98578391/13ed9194-cece-4f5d-8e7c-456b86ad0fb2)

2. Set Environement Variable

![image](https://github.com/JanithDisanayake/Web-API/assets/98578391/a9f3ad42-f9ee-4a5c-903c-30c37c0b65dd)

3. Now your App is ready

![image](https://github.com/JanithDisanayake/Web-API/assets/98578391/9163b191-0bc3-40cd-b88d-fa991e1fbfeb)
* You can click **Function URL** and check the applications is working 

## ❗❗ Considerations ❗❗
* This lambda is open to public bu Using Public URL
* It might lead to a DDOS attach by someone else 
* If you want you can manage lambda by using `AWS API Gateway`