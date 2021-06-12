### Deploying to GitHub Pages

1. Get telegram api keys from here: https://my.telegram.org/apps

2. Update `.env` file with the above keys 

3. Update `homepage` property (**URL**) at the app's `package.json` file with `https://ryanamaral.com/telegram-react/`

4. Update npm: `$ npm update`

5. Install react-app-rewired: `$ npm i react-app-rewired`

6. Deploy to GH Pages: `$ npm run deploy`

7. Done! Published at: https://ryanamaral.com/telegram-react/