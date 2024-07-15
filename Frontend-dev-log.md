Create project:
```Bash
npx create-react-app my-app --template typescript

# or

yarn create react-app my-app --template typescript

  npm start
    Starts the development server.

  npm run build
    Bundles the app into static files for production.

  npm test
    Starts the test runner.

  npm run eject
    Removes this tool and copies build dependencies, configuration files
    and scripts into the app directory. If you do this, you can’t go back!

We suggest that you begin by typing:

  cd investutil-front-public
  npm start
    
```
```Bash
add Repo github as remote
git remote add origin https://github.com/investutil/investutil-front-public.git
git branch --set-upstream-to=origin/main main
git config pull.rebase true
git pull
git add .
git commit -m "Initial commit"

git push
```
```
npm install react-router-dom
```


## Install Tailwind CSS
```Bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p


```
### then config this tailwind.config.js file
```javascript
module.exports = {
  purge: ['./src/**/*.{js,jsx,ts,tsx}', './public/index.html'],
  darkMode: false, // or 'media' or 'class'
  theme: {
    extend: {},
  },
  variants: {
    extend: {},
  },
  plugins: [],
}
```

### Modify src/index.css

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

```bash
npm install @fortawesome/fontawesome-svg-core @fortawesome/free-solid-svg-icons @fortawesome/react-fontawesome
npm install --save-dev @babel/plugin-transform-private-property-in-object
```


