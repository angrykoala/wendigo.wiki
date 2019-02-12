### Requirements

To start using Wendigo for testing or browser automation. Make sure you've got [NodeJS](https://nodejs.org/en/) 8.0.0 or superior and npm installed in your system. You can check if they are installed and their versions with the following commands:

```bash
node -v
```

```bash
npm -v
```
### Installing Wendigo

You should install Wendigo in your npm project (usually as a dev dependency):

```bash
npm install --save-dev wendigo
```

### Usage

After that, you can use it with your favorite test suite or standalone in a JavaScript file

```js
const Wendigo = require('wendigo');

async function getMyPageHeader(){
  const browser = Wendigo.createBrowser();
  await browser.open("http://my-page");
  return await browser.text("h1");
}

getMyPageHeader().then((text)=>{
  console.log(text);
});
```

Remember to check the [Documentation](https://github.com/angrykoala/wendigo#readme) for the full API


If you find any problem, please check our [Troubleshooting](https://github.com/angrykoala/wendigo#troubleshooting) for solutions to the most common problems, or fill an [issue](https://github.com/angrykoala/wendigo/issues/new) if it appears to be a bug or lacking feature with Wendigo.

