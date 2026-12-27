# webpack-template
Template repository for projects using webpack

**Warning**: Make sure the "Include all branches" box is **unchecked** when creating a new repository with this as the template repository.

Installations: `npm install`

Make `dist` folder for production: `mkdir ./dist`.

Build Project for production: `npm run build`

Run Dev Server: `npm run dev`

Deploy Project:
1. Run `git branch gh-pages` only on the first deploy. Rest of the steps should be done every deployment or redeployment.
2. Ensure all work is commited. Run `git status` to check.
3. Run `git checkout gh-pages && git merge main --no-edit`.
4. Run `npm run build`.
5. Run the following in order:
```bash
git add dist -f && git commit -m "Deployment commit"  
npm run deploy  
git checkout main
```
6. On GitHub, change **Source Branch** to `gh-pages`.

Links:
- [Dev Server](http://localhost:8080/)
- TOP articles for Webpack: 
  1. [Webpack](https://www.theodinproject.com/lessons/javascript-webpack)
  2. [Project: Restaurant Page](https://www.theodinproject.com/lessons/node-path-javascript-restaurant-page)
  3. [Revisiting Webpack](https://www.theodinproject.com/lessons/node-path-javascript-revisiting-webpack)
- [Webpack Modes Tutorial](https://webpack.js.org/guides/production/)
